## When beginning a ticket

1. Assign yourself to the ticket.
1. Read the *whole* ticket, then check the [Wiki](https://github.com/pohutukawa-2019/foodlist/wiki) if additional information is required.
1. If you need any further clarification about how the ticket should be worked on, speak to one of your lead developers.
1. When you feel you have all the information needed to commence development, move the ticket to **In Progress**.
1. `git pull` latest on the `development` branch.
1. Create a new branch with the following naming: `[issue-number]-[brief-title-in-kebab-case]`,  
e.g:
`5-create-food-component`

## When finishing a ticket

1. Check that your work is fully tested. You didn't forget to write tests, did you?
1. `git pull origin development` into your branch. 
1. Handle any merge conflicts, check all tests are *passing* and then push your branch to GitHub.
1. Create a **Pull Request** (the branches selected by default should be correct) of your current branch into `development`.
1. Add `Closes #[issue-number]` to the PR comments as well as any other comments the Reviewer will need to know about.
1. Select all of your lead developers as a **Reviewer**, and make yourself an **Assignee**.  
(The lead developer that takes on your PR will also assign themselves as an assignee - so you know who to talk to about requested changes)
1. Go over to your lead developers and let them know that you have made a **Pull Request**. Please bear with them as they may already have several waiting in the queue!
1. Take a look at other **Open** and unassigned tickets in preparation for what you might work on next. Ask your lead developers whether to begin on a new ticket, or if you're lucky - they will be finished with your PR.

## If your PR has Changes Requested

1. Make the changes requested by the **Reviewer** (feel free to approach them to talk about them!) and make sure to click **_resolve conversation_** once those changes have been made.
1. `git pull origin development` into your branch. Handle any merge conflicts, then push your branch to GitHub.
1. Let your **Reviewer** know that you have made the requested changes.

## When your PR has been Approved

1. You can now click the magic green **Merge** button! Merge your code into `development` 😁.
1. Delete your branch.
1. Celebrate! But not for too long, there's more work to do yet! 😉