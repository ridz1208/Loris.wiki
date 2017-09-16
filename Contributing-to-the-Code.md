## Making a Pull Request

### Preamble

As part of the **open source** community on _**GitHub**_, **_LORIS_** welcomes any contribution to the code issued by collaborators or any other member of the open source community. The following document is meant to aid in **understanding the process** of issuing pull requests to the **_LORIS_** codebase. Following the guidelines below helps streamline the review process and allows for safer and faster release cycles. 

### Procedure

_In order for a Pull Request to be processed as quickly as possible, it is crucial for each party involved to fulfill their responsibilities as follows._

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

_Branch and Milestone selection will depend on the type of changes in the code:_

 - **Bug Fixes**
   - Branch: `bugfix`
   - Milestone: _Bug Fix Release_
   - Content: Generally these changes do not require SQL scripts and are concise with the sole objective to correct on single problem in the code.

 - **Minor Changes** and **Small Features**
   - Branch: `minor`
   - Milestone: _Minor Release_
   - Content: Features affecting self-contained components such as modules. Additions to Libraries, API or modules that do not change and function signatures. 

 - **Major Changes**, **Non Backwards-Compatible Changes** and **Large Features**
   - Branch: `major`
   - Milestone: _Major Release_
   - Content: Any change modifying a function signature in a library class. Features require extensive LORIS-wide testing. New complex systems and features spanning across multiple modules and libraries. Deprecated functions clean-up.

### Special cases
 
 - When a Pull Request contains **multiple types** of changes, it is suggested to divid the PR into multiple smaller ones when possible and issuing them separately; smaller pull requests are easier to review and tend to contain less of a risk of damage to the remainder of the code.

 - In the event that a Pull Request can not be subdivided into smaller ones, it should be categorized in respect to the **most impacting change** it contains (i.e. a PR containing both bug fixes and minor features would be considered as a minor feature request and would then be issued to the minor branch).

## Understanding Labels (_Developer_ and _Repository manager_)

![](https://via.placeholder.com/15/66ff66/000000?text=+) **Add to Release Notes**
  - _Description_: 

![](https://via.placeholder.com/15/800080/000000?text=+) **API**
  - _Description_: 

![](https://via.placeholder.com/15/000000/000000?text=+) **Blocked**
  - _Description_: 

![](https://via.placeholder.com/15/f7c6c7/000000?text=+) **Bug Fix**
  - _Description_: 

![](https://via.placeholder.com/15/d4c5f9/000000?text=+) **Caveat for Existing Projects**
  - _Description_: 

![](https://via.placeholder.com/15/006b75/000000?text=+) **Cleanup**
  - _Description_: 

![](https://via.placeholder.com/15/d93f0b/000000?text=+) **Critical to release**
  - _Description_: 

![](https://via.placeholder.com/15/ff99cc/000000?text=+) **Discussion Required**
  - _Description_: 

![](https://via.placeholder.com/15/F0FFFF/000000?text=+) **Document for Release**
  - _Description_: 

![](https://via.placeholder.com/15/ffffcc/000000?text=+) **Documentation**
  - _Description_: 

![](https://via.placeholder.com/15/1d76db/000000?text=+) **Feature**
  - _Description_: 

![](https://via.placeholder.com/15/66ccff/000000?text=+) **"Help! I don't understand Travis!"**
  - _Description_: 

![](https://via.placeholder.com/15/DDDDDD/000000?text=+) **Meta**
  - _Description_: 

![](https://via.placeholder.com/15/ff5050/000000?text=+) **Needs Rebase**
  - _Description_: 

![](https://via.placeholder.com/15/eb6420/000000?text=+) **Needs Work**
  - _Description_: 

![](https://via.placeholder.com/15/09570E/000000?text=+) **Passed Manual Tests**
  - _Description_: 

![](https://via.placeholder.com/15/bfe5bf/000000?text=+) **SQL**
  - _Description_: 

![](https://via.placeholder.com/15/5319e7/000000?text=+) **Testing**
  - _Description_: 

![](https://via.placeholder.com/15/064785/000000?text=+) **UI**
  - _Description_: 

## Using Projects (_Repository manager_)

