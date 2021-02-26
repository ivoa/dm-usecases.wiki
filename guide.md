# Contributor Guide

## General rules 
* Be as concise as possible
* Sign-up your Wiki contributions
* Document your contributions in the `code` repository with `README` files
* `README` must be written in light markup language (RST, MD or txt)
* Avoid storing code in this repository, put links and `how to` tips in the `README` instead. 

## Contributions
### Adding a new use case
* A new-sub directory must be created in `usecases`.
* The sub-directory name must denote the purpose of the use-case.
* A `README` file describing the usecase must be set at the usecase root.
* A `raw_data` subdirectory must be ceated at the usecase root.
* `raw_data` contains one or more datasets which content matches the usecase.
* A `README` can be added in `raw_data` to tell more about the raw datasets.

### Adding a new proposal
* Create a folder of the usecase directory
* Give that folder a name that allows to easily identify the proposal (e.g json_proposal for a proposal based on json serialisation)
* Put a `README` there
* Repeat this operation for all usecases processed by your proposals

### Publishing contribution
* Contributions must be published by using Pull Requests (PR)
* We people can work on either their clone or their own branch. In the latest case, the branch must be named in the way that the author can be easily identified
  
### Notification
* People can be notified on the changes on the repository by activating the notification (`watch` popup on the top right).

### Wiki contributions
* Wiki contributions must reasonably short
* Each contribution must be signed
* The Wiki is not he place for discussions. Discussions must take place in the issues
* Contributor must not create new Wiki sections. It is however possible to create new page within an existing section