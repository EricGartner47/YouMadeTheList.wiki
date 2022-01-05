# Redux State

```javascript
{
   users: {
      1: {
         id: 1, 
         firstName: "Demo"
         lastName: "User"
         username: "DemoUser",
         email: "demo@demoemail.com"
         hashedPassword: 1234
      },
   },
   Lists: {
      1: {
         id: 1,
         name: "Groceries",
         userId: 1
      },
      2: {
         id: 2,
         name: "Christmas Presents",
         userId: 1
      },
   },
   Tasks: {
      1: {
         id: 1,
         name: "Milk",
         notes: "Remember the Milk"
         dueDate: Dec 13 2021 07:15
         completed: false,
         listId: 1
         userId: 1
      },
      2: {
         id: 2,
         name: "Eggs",
         notes: "Remember the Eggs"
         dueDate: Dec 13 2021 07:15
         completed: false,
         listId: 1
         userId: 1
      },
      3: {
         id: 3,
         name: "Pasta",
         notes: "Remember the Pasta"
         dueDate: Dec 13 2021 07:15
         completed: false,
         listId: 1
         userId: 1
      },
      4: {
         id: 4,
         name: "Sauce",
         notes: "Remember the Sauce"
         dueDate: Dec 13 2021 07:15
         completed: false,
         listId: 1
         userId: 1
      },
      5: {
         id: 5,
         name: "Brother",
         notes: "Brother wants new work boots"
         dueDate: Dec 20 2021 09:30
         completed: false,
         listId: 2
         userId: 1
      },
      6: {
         id: 6,
         name: "Sister",
         notes: "Sister wants perfume"
         dueDate: Dec 20 2021 09:30
         completed: false,
         listId: 2
         userId: 1
      },
      7: {
         id: 7,
         name: "Mom",
         notes: "Mom wants an iPad"
         dueDate: Dec 20 2021 09:30
         completed: false,
         listId: 2
         userId: 1
      },
      8: {
         id: 8,
         name: "Dad",
         notes: "Dad wants a new power tool"
         dueDate: Dec 20 2021 09:30
         completed: false,
         listId: 2
         userId: 1
      },
   },
   session: {
      user: {
         id: 1,
         username: 'Demo'
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Task name cannot exceed 200 characters in length",
         "List name cannot exceed 100 character in length"
      ]
}
```