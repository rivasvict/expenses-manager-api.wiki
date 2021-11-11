Document description of data model
====

### Motivation

The idea behind this document is to have a clear vision and details about how the data is modeled in the expenses tracker application.

### Instances of the system:

1. **User**
2. **Accounts**
3. **Categories** (of expenses)
4. **Expenses**

### Some definitions:

1. **User:** This model concerns with the identification and configuration for the end user. It is the entry point of the app's core functionality. This entity has a many to many relationship with Accounts. The reason behind a many to many relationship between these two entities is that in the future, this app is thought to become a real-time app that would allow multiple users to interact with the same account. An user MUST always have at least an account related, by default an account should be set.
3. **Accounts:** This is the model that group root categories (categories without parent categories). A root category can ONLY have a relation to one account while an account can have multiple categories related to it. NO categories or expenses can be shared among accounts.
2. **Categories:** Are the way to classify Entries and other categories (sub-categories). This instance is a tree of Entries and or Categories [See image](https://docs.google.com/drawings/d/1tVRi4Kai8Ki_LUQdQy3_i7z09O54KSBWmrP_mxaNNUk/edit?usp=sharing) (Data structure example). Also, the whole idea of categories is that we can have a sum of all of its immediate children, regardless their children type (Entry or Category). No Category can be parent of another Category that is in an upper node level in the tree branch. Categories can have two different types: Income and outcome. **IMPORTANT:** Entries from categories that differ from type, must never be in the same branch of the tree.
4. **Entries:** Are the number the user enters to register an expense or an income. These are the leafs of our tree, meaning that they cannot have children and can ONLY be related to Categories (which they belong to). These entities are what the tree will use to sum and calculate the total of expenses of a Category plus the sum of other total of sibling Category.

### Instances data definition:

**CONSIDERATION:** Please consider this system is meant to work with a [document oriented database](https://en.wikipedia.org/wiki/Document-oriented_database). The reason for this is that the base of this application are the categories which have more sub-categories which forms a tree. This has a more flexible and easy representation in document oriented DBs.

**Users:**
- id: \<String\>
- Name: \<String\>
- Last Name: \<String\>
- Password: \<String\> (Hashed password)
- Email: \<String\>
- Accounts: \<Array\> String (reference to account)

**Account:**
- id: \<String\>
- Name: \<String\>
- Currency: \<Enum\> (USD - CAD)
- Description: \<String\>
- Income_Categories: \<Array\> String (reference to category)
- Outcome_Categories: \<Array\> String (reference to category)

**Categories:**
- id: \<String\>
- Name: \<String\>
- Description: \<String\>
- Creation date: \<Date\>
- Type: \<Enum\> (Income - Outcome)
- Expenses: \<Expenses\> (embedded expenses documents)
- Parent: \<Array\> String (reference to parent category)
- Path: \<String\> path of Ids that belong to the same node tree

**Expenses:**
- id: \<String\>
- Amount: \<String\>
- Description: \<String\>
- Date: \<Date\>

### The data model diagram
https://drive.google.com/file/d/1g4LdwaxgkuEWsg4u-DWGylwfddO5gTYM/view?usp=sharing

### For implementation (Of categories tree representation)

As for implementation we are going to use [model tree structures pattern with materialized paths](https://docs.mongodb.com/manual/tutorial/model-tree-structures-with-materialized-paths/) because this approach simplifies the work with sub trees (normally querying descendants for summarizing category totals). It is also considered more performant than parent approach which was the second option.