A task is a concrete piece of work for a project, and takes the form of an issue on a [github Project](https://help.github.com/articles/about-project-boards/). It may be written by an RA directly, or by one of us.

## Workflow

The workflow for working on tasks on a github Project is as follows:

1. **Make an Issue with a Description** We may give you a task in person in which case it is your responsibility to write up a description for the task on the github Project. You should start by creating a Note in the appropriate column The title should be short and informative. Now, convert the Note to an Issue. The issue description should be sufficiently detailed so that a quick glance will tell the reader (i) the purpose of the task, (ii) the proposed methodology, (iii) what the inputs are (and where they can be found) and (iv) what the outputs are (and where they can be found). If we assign a Note without a description to you on the Project, the first step is to fill out the description. If there is a clear methodology to be followed on the task ex-ante (e.g. step 1: download shapefiles, step 2: edit boundaries, step 3: save to /output/) then this should be added, but if the task is more open ended then just the purpose is fine.

2. **Assign a reviewer** Before work is started, a PhD student or professor should be assigned to review the task. Simply assign that person to the Issue. It is the assignee's to pick a reviewer if one has not been assigned.

3. **Write a Summary Post and Move to Review** When work is complete, write one comment on the issue summarizing (i) the purpose of the task, (ii) the work you did and (iii) where the output can be found, tag your reviewer and then move the issue to the "For Review" column.

## Task Description and Deliverables

A task should precisely state in the description both its aim and deliverables so that these are immediately clear to someone reading the card who is not familiar with the work done so far. The more detail the better. Importantly, if you write your own issue, please stick to this standard because a shorthand explanation for yourself may not be clear to a new reader.

A task will always be comprised of various sub-tasks (sometimes, in a very simple task, this will be the task itself). These should be written down in a check-list (see https://guides.github.com/features/mastering-markdown/ to see how to create a checklist), and marked off as you progress. The items in the check list should be short, but when combined with the task description should be immediately clear to the reader what is involved in each step, much in the same way as function names indicate what the function does.

## Commenting

You should comment on the issue as you progress on the task:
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
    - A detailed summary of the work you have done. Note the line numbers of added/modified code. 
    - Where the output is stored
    - A reference to the github commit where the work is completed.
- You should then write a final comment tagging the reviewer (e.g. @mgechter this task is now ready for review)
- Move the issue from the current column to the "For Review" column next to done.

## Keep it short!

Each task should have a narrowly defined description. If you have a large tasks involving many components, or need to do follow up work continuing on from an old task (e.g. you found some data, and now have to clean and analyze it), please make separate tasks for each component. Many issues with narrowly defined objectives and outputs are easier to navigate, digest and review than single issues with many comments.

## Reviewing Tasks

The job of the peer reviewer is to verify that:
- The deliverable is clear, complete, and conforms to the standards above
- Files committed to the repository conform to our organizational and code style rules
- Empirical and theoretical results are clear and appear correct

When requesting peer review the assignee can request feedback in addition to the above: e.g., particular code or results that need a careful check.

It is not typically the job of the peer reviewer to go over every detail of the output and every line of code. While commenting on fine points of code style from time to time is fine, for example, this should not be the primary content of the peer review.

Once a peer review is complete, the reviewer should make a comment on the card making clear the review is complete and move the task to the "Done" column.

Review should be completed within one week of assignment for review.