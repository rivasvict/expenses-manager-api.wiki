Document description of data model
====

### Motivation

The idea behind this document is to have a clear idea and details about how the data is modeled in the expenses tracker application.

### Instances of the system:

1. **User**
2. **Accounts**
3. **Categories** (of expenses)
4. **Expenses**

### Some definitions:

1. **User:** This instance can only have a one to many relationship with Accounts. An user can have many accounts but an account cannot be related to more than one user. An user MUST always have at least an account related, by default an account should be set.
3. **Accounts:** These are the instances that group root categories (categories without parent categories). A root category can ONLY have a relation to one account while an account can have multiple categories related to it. NO categories or expenses can be shared among accounts.
2. **Categories:** Are the way to classify expenses and other categories (sub-categories). This instance is a tree of expenses and or categories [See image](https://drive.google.com/file/d/1tRYBqBtxMIU-1HzR72MYlvP5bSebfjiV/view?usp=sharing) (Data structure example). Also, the whole idea of categories is that we can have a sum of all of its immediate children, regardless their children type (expense or category). No category can be parent of another category that is in an upper node level in the tree branch. Categories can have two different types: Income and outcome. **IMPORTANT:** Expenses from categories that differ from type, must never be in the same branch of the tree.
4. **Expenses:** Are the number they user enters to register a expense. These should save a date and a number representing the cost of the expense.These are the leafs of our tree, meaning that they cannot have children and can ONLY be related to categories. These instances is what we use to sum and calculate the total of expenses of a category plus the sum of other total of sibling category.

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
- Categories_income: \<Array\> String (reference to category)
- Categories_outcome: \<Array\> String (reference to category)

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

As for implementation we are going to use [model tree structures pattern with materialized paths](https://docs.mongodb.com/manual/tutorial/model-tree-structures-with-materialized-paths/) because this approach simplifies the work with subtrees (normally querying descendants for summarizing category totals). It is also considered more performant than parent approach which was the second oprion