## Making a Pull Request

### Preamble

As part of the **open source** community on _**GitHub**_, **_LORIS_** welcomes any contribution to the code issued by collaborators or any other member of the open source community. The following document is meant to aid in **understanding the process** of issuing pull requests to the **_LORIS_** codebase. Following the guidelines below helps streamline the review process and allows for safer and faster release cycles. 

### Procedure

In order for a Pull Request to be processed as quickly as possible, it is crucial for each party involved to fulfill their responsibilities as follows.

The tasks below lie with the _**Developer issuing the Pull Request**_:
   1. Choosing the **correct branch** to issue the Pull Request. See _Choosing Branch and Milestone_ section below
   1. Provide a **clear description** for the Pull Request. Following the suggested template is generally the best option.
   1. Adding any necessary **related PRs, tickets or context** documents.
   1. Selecting the **milestone** that matches the branch and thus reflects the type of code changes.
   1. Selecting **appropriate labels**. Labels are explained in details below.
   1. When possible **selecting a reviewer**. The best reviewers are the module experts (often suggested automatically on GitHub).

The tasks below lie with the _**Senior Developers and Repository Managers**_:
   1. Confirm choice of **Branch**, **Milestone**, **Reviewers** and **Labels**.
   1. Make **suggestions for testers** through comments. Different sections of codes can have different independent testers.
   1. Assign the Pull Request to a **project** to reflect which **LORIS release** it will be in.

## Choosing Branch and Milestone (_Developer_)

Branch and Milestone selection will depend on the type of changes in the code: 
 - **Bug Fixes**
   - Branch: `bugfix`
   - Milestone: _Bug Fix Release_
   - Desc: Generally these changes do not require SQL scripts and are concise with the sole objective to correct on single problem in the code.

 - **Minor Changes** and **Small Features**
   - Branch: `minor`
   - Milestone: _Minor Release_
   - Desc: Features affecting self-contained components such as modules. Additions to Libraries, API or modules that do not change and function signatures. 

 - **Major Changes**, **Non Backwards-Compatible Changes** and **Large Features**
   - Branch: `major`
   - Milestone: _Major Release_
   - Desc: Any change modifying a function signature in a library class. Features require extensive LORIS-wide testing. New complex systems and features spanning accross multiple modules and libraries. Deprecated functions clean-up.

### Special cases
 
When a Pull Request contains _**multiple types**_ of changes, it is suggested to divid the PR into multiple smaller ones when possible and issuing them separately; smaller pull requests are easier to review and tend to contain less of a risk of damage to the remainder of the code.

In the event that a Pull Request can not be subdivided into smaller ones, it should be categorized in respect to the most important change it contains (i.e. a PR containing both bugfixes and minor feature would be considered as a minor feature request).

## Understanding Labels (_Developer_ and _Repository manager_)

- **Add to Release Notes**
  - _Description_: 
- **API**
  - _Description_: 
- **Blocked**
  - _Description_: 
- **Bug Fix**
  - _Description_: 
- **Caveat for Existing Projects**
  - _Description_: 
- **Cleanup**
  - _Description_: 
- **Critical to release**
  - _Description_: 
- **Discussion Required**
  - _Description_: 
- **Document for Release**
  - _Description_: 
- **Documentation**
  - _Description_: 
- **Feature**
  - _Description_: 
- **"Help! I don't understand Travis!"**
  - _Description_: 
- **Meta**
  - _Description_: 
- **Needs Rebase**
  - _Description_: 
- **Needs Work**
  - _Description_: 
- **Passed Manual Tests**
  - _Description_: 
- **SQL**
  - _Description_: 
- **Testing**
  - _Description_: 
- **UI**
  - _Description_: 

## Using Projects (_Repository manager_)

