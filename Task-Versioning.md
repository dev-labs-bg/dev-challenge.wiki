Okay, here's the task:

The idea is to create a TODO system that has changeable tasks and assessments. That alone is the whole problem - the changeability.
We need to be able to create tasks and assign them to users as "todos". Each task has 
an assessment method - exam, answer to a question or micro project. Each assessment method 
has different ways of examing the person if he's completed the task correctly. For example, the exam
has multiple questions with predefined answers to it. The users needs to answers all of the questions correctly
to pass this assessment method. The "answer to a question" is just a simple question with an open textarea where
the user can input whatever he likes. Afterwards, an admin sees his answer and decides whether the answer is correct
or not. The project assessment is a link to the project on github.

So, in a few words, the problem is when we've already created a task with an exam assessment, assigned that
to a couple of users and afterwards decided that we want this to be an open answer assessment, not an exam.
We need to build the system in a way that users who have the exam done ( submitted ) or doing it at the moment
or just have the exam assigned continue with that version of the assessment.

In other words, when we change the task from exam assessment to open answer, the users that already have 
exam attached continue with the exam - only the users that are assigned this task after the change should do 
the newly assigned assessment.

When a task is assigned to an user, we're creating a todo. The same task can be assigned multiple times
to the same user because the user can fail ( when he doesn't fill in the exam correctly or the admin
denies his open answer request, etc ). When the user fails, the same todo is attached to him again so we
could track how many times he's failed. When he succeeds, all's done with that todo, he proceed to the
next one.

Tasks also have categories. A task can only belong to a single category, be it front end, back end or something else.
All's good with that, but when we have a task that has assigned users ( we've created todos for them ) and decide
to change the category from front end to back end, the users that have that task in the front end should still continue
to have that task, unchanged. After the change, when we start assigning users to the back end section, they will
receive this task as well. Also, the assessment should drop when we change categories - e.g. we have an exam to
the task but the task is front end - there's a large chance that the questions in the exam are front end related so they 
shouldn't be attached to new version of the task, they should only stay to the previous version. The new version would
have to build another exam with back end questions, of course.

If you have troubles understanding all of this, let's meet in person and talk about it. This is meant to be a big picture
overview although it got quite long.

Here's my version of handling the task at hand:

Tables:

**tasks**

id | title | description | disabled | created_at | updated_at

**task_version**

id | task_id | category_id | assessment_type_id ( Exam, Answer to a Question, Project ) | time_estimation | position | created_at | updated_at

**todos**

id | user_id | task_version_id | finished | reviewed | passed | active | assigned_time (we remove position from here)

**questions** ( read the explanatation if it's confusing )

id | task_version_id | body | created_at | updated_at

**categories**

id | name | disabled | created_at | updated_at

Explanation:

**tasks**

The tasks table has only title and description fields - if they are changed, they change everywhere, we don't mind that.
The disabled field is like a soft delete, that task won't be assignable to other users if it's disabled, but users that
already have it assigned should do their todos.

**task_version**

Here we place the version of the task. Each time we change a category, assessment, estimation or position ( position is
just the order in which tasks are assigned, it's not so important, let's not discuss it ), a new version of the task is created.
Previous users stick to the previous version, new ones - to this. That way the changes don't interfere with the old users.

**todos**

Todos are linked to the task_version instead of the task table. That's how we differentiate which todos are connected to
which task versions. Even if we have multiple task versions, this way they won't get intertwined. The other field are
irrelevant to our problem.

**questions**

Questions are the assessments, in a way. They are connected to the task version as well because they can also change.
E.g. We have an exam of 8 questions but decide to change the assessment type to Project. Now, we expect a link, not
an exam. So a new task version needs to be created to store the project assignment ( question ) while the exam needs
to stay for the users that already have submitted the task as an exam or are doing it at the moment.

**categories**

Nothing special here except the disabled field. If don't wish new users to apply for Front end, we disable the category.
We don't delete it because all of the data previous users have entered will get lost as well.

Thank you for reading all of this, if you still have strength after this, I'll be waiting in the silent room. ( тън тън тън тъъъъън )
