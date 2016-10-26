The plot of this project takes place entirely on the GitHub universe. We use tools that have been provided to implement and plan the project.

One of such tools is the [Projects feature](https://github.com/awesource/unitics/projects) which provides a [Kanban](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=14&cad=rja&uact=8&ved=0ahUKEwiVxuq6_ObPAhXBJZoKHenTDHoQFghkMA0&url=https%3A%2F%2Fleankit.com%2Flearn%2Fkanban%2Fwhat-is-kanban%2F&usg=AFQjCNFqf2JEt6tmbOWPCcMXnfS4t6XROQ&sig2=qqW-NJWO86CgqcZGKaVGcA) style dashboard for project planning.

For a quick introduction to kanban, a simple version of its wikipedia article is a good place to start. [https://simple.wikipedia.org/wiki/Kanban](https://en.wikipedia.org/wiki/Kanban). Kanban is a lean software development philosophy, that's all you need to know for now (if you hate wikipedia).

In a Kanban system, columns are used to split projects into categories and cards are used to split the columns into smaller chunks. Columns are arranged in order of hierarchy and cards travels from columns to columns until they reach the column with the highest hierarchy.

This page is meant to serve as a guide to explain our choice of columns, their hierarchical equivalence and the rules that defines how cards should travel within the hierarchy.

###### Columns
The columns below are listed in ascending order of hierarchy. Column names are literal and self-explanatory.

1. The Todo column
2. The InProgress Column
3. The InReview Column
4. The Completed Column

##### Cards
Cards are used to represents issues and tasks that needs to be completed as parts of a milestone.

Workflows
---

| S/N | Title | Documentation |
|---  |:---: | --- |
|1    | Code Integrations/Deployments| [_link_](#) |

###Strategies
===

We are going to use an iterative model of development for this project. In other words, our development processes will be done in cycles.

For the time being we will work with 2 cycles (at least 2 more cycles may be added later):
* Build Cycle
* Alpha Cycle

##### Build Cycle

The purpose of this cycle is to introduce a new build of the project, with a few new features.  
This cycle is expected to last 1 business week: Monday to Friday.  
Monday to Thursday are for Coding/Implementation.  
Friday is for code reviews.

##### Alpha Cycle

The purpose of this is to introduce a new alpha version of the project which will be tested under real-world conditions, but in a very controlled environment.  
This cycle is expected to last 1 month.
The first 3 weeks will comprise of 3 Build Cycles (described above).  
The 4th week (plus whatever days are left in the month after the 4th week) is for:
* Testing
* Integration
* Documentation
* Deployment
* Training and Support

Since the project is currently for in-house use only, the target audience of this cycle will be a very small subset of the in-house staff.

For an explanation of the software development processes stated above, please see [Software Development Processes](https://github.com/awesource/unitics/wiki/Software-Development-Processes)
