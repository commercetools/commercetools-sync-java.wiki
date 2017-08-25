# Main Goal
The category sync should be able to handle concurrent execution of category creates and updates. 
## Impediments
1. The parent field on a CTP Category is a reference to a parent Category, which means it should be already existing (with an id) on CTP.
1. Category "ChangeParent" update actions, expects it's value to be a reference to a parent Category, which means it should be already existing (with an id) on CTP.
1. Points 1 and 2 infer that a child category can not be fully (with the reference to it's parent) created, if the parent is still not on CTP.
1. The sync should not expect the given list of categories/drafts to be in hierarchical order, which means that a child Category could preceded it's parent Category in the given list of categories.
1. As quoted by CTP documentation: Changing parents should not be done concurrently. Concurrent changes of parent categories might currently lead to corrupted ancestor lists (paths). 
## Solution Concept
Therefore a solution is devised which:
- Handles category sync given a list of categories with any order.
- Handles concurrent execution, when possible, of category sync as opposed to a fully blocking implementation.
## Solution Concept in the form of an example
### Given
1. In one batch, the user has an array of 6 categories represented by the following ids (key): (1, 2, 3, 4, 5, 6) that he will pass to the sync module on his CTP project.
1. Categories 1, 2, 3, 4 and 5 are new categories that don't exist yet in his CTP project. Category 6 already exists in the project.
1. The user calls: `categorySync.sync(categories);`
### Algorithm
* From the input list of drafts, add each category draft with a non-existing parent in "keyToId" cached map to a map `categoryKeysWithMissingParents` (mapping from parent key to list of subcategory keys).
* Remove (set to null) the parent reference from the drafts.
````
categoriesWithMissingParents =
  1 -> [2,3]
  4 -> [5]
  7 -> [10]
````
* a. From the input list of drafts, add each category draft non-existing in `keyToId` cached map to a list of `newCategoryDrafts`. 
 b. From the input list of drafts, add each category draft existing in `keyToId` cached map to a list of `existingCategoryDrafts`. 
````
newCategoryDrafts = [1, 2, 3, 4, 5]
existingCategoryDrafts = [6]
````
* For each category draft in `existingCategoryDrafts`, add the key of the draft to `categoryKeysToFetch`
````
categoryKeysToFetch = [6]
````
* 1. Issue CREATE requests to CTP in parallel on the list `newCategoryDrafts`.
  2. On each successful category create:
* * Add the created category keys to `processedCategoryKeys`.
````
processedCategoryKeys = [1, 2, 3, 4, 5]
````
* * Add a key to id mapping for the newly created category to `keyToId` map.
* *  Check if it exists in `categoryKeysWithMissingParents` as a missing parent, if it does then it's children are now ready to update their parent field references with the created parent category. For each of the child keys do the following:
i. Add the key to the list `categoryKeysWithResolvedParents`.
````
categoryKeysWithResolvedParents = []
````
ii. If the key was in the `newCategoryDrafts` list, add the category created to the `categoryDraftsToUpdate` list. (The draft is created from the created Category response from CTP but parent is taken from the `categoryKeysWithMissingParents`)
```` 
categoryDraftsToUpdate = [
{categoryDraft2} -> {category 2},
{categoryDraft3} -> {category 3},
{categoryDraft5} -> {category 5},
]
````
iii.  If the key was not in the `newCategoryDrafts` list, add it to the list `categoryKeysToFetch` 
````
categoryKeysToFetch = [6]
````
* Fetch all those categories in the `categoryKeysToFetch` list, add to map `categoryDraftsToUpdate`. 
* * If the the draft exists in the input list:-
* * * a copy is created from it.
* * * If the parent reference on the draft is null, It means the parent might not yet be created, therefore the parent from the fetched category is used. This is to avoid having the error callback being called for unsetting a parent (which is not possible by the CTP API).
* * If not, the draft is copied from the fetched category.
* * If the key of the category exists in the `categoryKeysWithResolvedParents`, overwrite the parent with the
parent saved in `categoryKeysWithMissingParents` for the draft.
````
categoryDraftsToUpdate = [
{categoryDraft2} -> {category 2},
{categoryDraft3} -> {category 3},
{categoryDraft5} -> {category 5},
{categoryDraft6} -> {category 6}
]
````
* All the categories in `categoryDraftsToUpdate` need to issue update actions. Split the list into 
* * `categoryDraftsNotRequiringChangeParent`; a list which has categories that contain update actions without "ChangeParent" update action.
* * `categoryDraftsRequiringChangeParent`; a list which has update actions containing `ChangeParent` update action. 
In this case they would look as follows:
````
categoryDraftsNotRequiringChangeParent = [6]
categoryDraftsRequiringChangeParent = [2, 3, 5]
````
* * Issue update actions for `categoryDraftsNotRequiringChangeParent` in parallel.
* * Issue update actions for `categoryDraftsRequiringChangeParent` sequentially (blocking). 
* * In both steps e and d, on each successful category update or unrecoverable update error (like 400; e.g. due to duplicated slugs), check if it exists in `processedCategoryKeys`:
* * * * If it does, do not increment the "updated" counter in statistics since it is considered as "created"/"updated" category already.
* * * * If it doesn't, increment `updated` counter and add to `processedCategoryKeys` to avoid updating again in later batches.
* * * * Check if the updated category key exists in "categoryKeysWithResolvedParents", if it does remove it from the `categoryKeysWithMissingParents`.
* Repeat process for next batch using the same instances of `keyToId`, `categoryKeysWithMissingParents` , `processedCategoryKeys`