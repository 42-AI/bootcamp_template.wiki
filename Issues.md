A full guide on how issues are handled in github can be found at the following [link](https://guides.github.com/features/issues/).

The bootcamp progression is guided by issues. They determine the objectives we need to achieve for each days.

## Issues organization

**Day issues** are reported in the project panel (they act as meta issues). Only this issues are reported in this panel in order to have a global overview of the project. 

<p align="center">
<img src="imgs/project_panel.png" width="550">
</p>

**Exercises issues** are associated with each days using a to-do list as shown below. The link the exercise issue is next to the corresponding item in the to do list. When closing an exercise issue, the box corresponding to the exercise must be ticked manually. 

<p align="center">
<img src="imgs/day_issues.png" width="450">
</p>

This allows us to see a progression bar associated with each day when an exercise issue is closed.

## Opening an issue 

* On GitHub, navigate to the main page of the repository.
* Under your repository name, click  Issues.
* Click New issue.

After creating an issue a number is associated with the issue (here "2"), this number will be used when closing the issue.

<p align="center">
<img src="imgs/issue_nb.png" width="450">
</p>

### Labels

When creating an issue, a label can be associated with a label. The three labels currently used are :
* PhaseXX (where XX is the number of the phase)
* documentation
* bug
<p align="center">
<img src="imgs/issue_label.png" width="450">
</p>

### Assigning an issue

You can assign yourself to an exercise issue, but check first if a person is already assigned to it. 


## Closing an issue (day)

An issue can be closed in the issue panel but we prefer using commits with a specific syntax for that.

The following words assiociated with an issue will close the issue :
* close
* closes
* closed
* fix
* fixes
* fixed
* resolve
* resolves
* resolved

Here, there is an example :

```
git commit -m "fix : close #2"
```

When closing an exercise issue, the box corresponding to the exercise must be ticked manually.