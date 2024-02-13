If you would like you can also create a GitHub Pull Request related to your Maintenance Request.

Edit the current version of the code list in csv format under 'current' directory - add new records, update name or description for existing ones, mark some as deleted or reinstate the previously deleted ones.

![image](https://github.com/uncefact/vocab-codes/assets/6890602/2a801a55-a9f1-4dac-a0f0-3384319b3a28)

You can always preview the changes before commiting them:

![image](https://github.com/uncefact/vocab-codes/assets/6890602/3a6360e9-7288-46ef-ada9-76f9ff2c1c6b)

Click on `Commit changes ...`, provide a commit message and choose the option `Create a new branch for this commit and start a pull request` 

![image](https://github.com/uncefact/vocab-codes/assets/6890602/84e259a3-4081-4ecb-a80c-11dbcf8f9dfb)

The new branch will be created with you commit and you will be brought to `Open a pull request page`:

![image](https://github.com/uncefact/vocab-codes/assets/6890602/c049f895-e458-48f8-b709-e8b63515748f)

Make sure to leave only the related code list and assign the right lables, it will speed up the review process.
Reference the related GitHub issue(s) that describe(s) the requested updates to the code list:

![image](https://github.com/uncefact/vocab-codes/assets/6890602/33086c99-e201-403f-b969-21bca59efc4b)

Click on `Create pull request`:
![image](https://github.com/uncefact/vocab-codes/assets/6890602/7dccfcf0-f09b-4c75-97a4-2a24d541c8a5)

Once the pull request is created a validation worflow is triggered. It performs some basic validation like cheking the the status or change indicator is set properly, that there are no duplicates ore removed records, that the file itself hasn't been accidentally deleted or renamed.

If all is OK the validation process will add a comment to your PR with a diff summary of your changes - which records were added or updated.

![image](https://github.com/uncefact/vocab-codes/assets/6890602/2386f724-b83f-4f9a-ae4c-5a99d9ae673c)

If not, the status check will fail for your commit and PR merge will blocked until validation passes. A comment with details about what caused validation failure is added to the PR when it's possible:

![image](https://github.com/uncefact/vocab-codes/assets/6890602/733a00e2-e6bf-44ad-aea1-488086621ec0)

In addition to the required status check your pull request requires at leaset one approved review and review from the code owners:

![image](https://github.com/uncefact/vocab-codes/assets/6890602/f62090ac-a74f-4770-a8ba-0dbc503854c4)


During review process the reviewer can leave comments and propose suggestions on how to fix the PR - that's really helpful as those suggestions are clear instructions how to fix the problem, easy to add and easy to apply.

![image](https://github.com/uncefact/vocab-codes/assets/6890602/cf5d9dac-8d3c-4d14-ae27-fcec7c84e0b8)


Another requirment - the branch needs to be up-to-date to be allowed to merged in. It guarantees that no changes will accidentaly clash or overwite one another. The history of a code list changes is linear and easy to read.
![image](https://github.com/uncefact/vocab-codes/assets/6890602/8aa87778-7fec-4946-a686-62e021b10ed1)


When the changes are approved and merged into main branch, another job is triggered that deploys them to https://test.uncefact.org/vocabulary/vocab-codes for review. It just takes a couple of minutes to update it.