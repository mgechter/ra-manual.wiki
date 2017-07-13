A task is a concrete piece of work for a project, and takes the form of a card on Trello. It may be written by an RA directly, or by one of us.

## Assignee and review

Each task should have an assignee and reviewer. Both members should be assigned to the task:
- The assignee should have "X is working on" label on the card when they are working on it
- The reviewer should have "For X review" label on the card

It is the responsibility of the card's author to assign both assignee and reviewer to the card. The reviewer should be Mike or Nick.

## Task Description and Deliverables

A task should precisely state in the description both its aim and deliverables so that these are immediately clear to someone reading the card who is not familiar with the work done so far. The more detail the better. Importantly, if you write your own card, please stick to this standard because a shorthand explanation for yourself may not be clear to a new reader.

A task will always be comprised of various sub-tasks (sometimes, in a very simple task, this will be the task itself). These should be written down in a check-list, and marked off as you progress. The items in the check list should be short, but when combined with the task description should be immediately clear to the reader what is involved in each step, much in the same way as function names indicate what the function does.

## Due dates

Each task will have a due date associated with them. Of course, it may become clear over the course of your work that you will finish before or after this deadline. This is fine, but you should comment and tag one of us (e.g. using the @ tag with our names) to update us about the deadline being missed at least one day in advance of reaching the deadline.

## Commenting

You should comment on the card as you progress on the task:
- Each time you complete a subtask, make a comment saying you have done so, what the work entailed and what is the commit number of the Github commit.
- You should add regular comments to tasks summarizing progress (ideally every 5 hours of work). The comment threads are your real estate and you are free to include updates as often as you find useful. Preliminary output, "notes to self," etc. are fine.
- If you have a question that requires input from another lab member, you should write a comment, including an '@' reference, that makes clear exactly what input is needed. E.g., '@mgechter, Where would you like me to store the data files?' Users should keep email notifications for '@' references turned on.
- It is up to you to judge the optimal time to request feedback. You should usually not send results until you have spent some time making sure they are correct and make sense. When you do request feedback, you should provide a clear and concise summary making clear the situation and exactly what input you need. At the same time, you should not feel shy about requesting feedback when you are confident it will be efficient and valuable.
- No task should be left for more than one week without a comment updating the status, even if the comment only says: "Have not done any work on this task in the last week".
- If you have an important interaction about a task outside of GitHub -- in person, over IM, etc. -- add a comment to briefly summarize the content of that interaction and the conclusions reached.

## Finishing Tasks

Once you have finished a task, you should:
- Ensure that the deliverable meets our standards as outlined above
- Write a final comment in the thread with:
    - A detailed summary of the work you have done
    - Where the output is stored
    - A reference to the github commit where the work is completed.
- You should then write a final comment tagging the reviewer (e.g. @mgechter this task is now ready for review)
- Move the card from the current list to the "For Review" list next to done.

## Keep it short!

Each task should have a narrowly defined description. If you have a large tasks involving many components, or need to do follow up work continuing on from an old task (e.g. you found some data, and now have to clean and analyze it), please make separate tasks for each component. Many cards with narrowly defined objectives and outputs are easier to navigate, digest and review than single cards with many comments.

## Reviewing Tasks

The job of the peer reviewer is to verify that:
- The deliverable is clear, complete, and conforms to the standards above
- Files committed to the repository conform to our organizational and code style rules
- Empirical and theoretical results are clear and appear correct

When requesting peer review the assignee can request feedback in addition to the above: e.g., particular code or results that need a careful check.

It is not typically the job of the peer reviewer to go over every detail of the output and every line of code. While commenting on fine points of code style from time to time is fine, for example, this should not be the primary content of the peer review.

Once a peer review is complete, the reviewer should make a comment on the card making clear the review is complete and move the task to "Done".

Review should be completed within one week of assignment for review.