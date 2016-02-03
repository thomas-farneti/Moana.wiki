With this project we want to provide a solution at the Vehicle Rooting Problem through a Multi-Agent System approach, in particular we want to build an autonomous auto-organized system. In order to solve this problem we choose to split it in simple incremental steps, in this way we can start from a base simple scenario and proceed through a more complex one.
In the following there are the requirements for the steps we identified

Step 1
-----------
The first scenario is composed by: an infinite number of vehicles with a fixed capacity and a batch or a stream of orders of different sizes. The system have to produce a sequence of tuples representing the best solution to the planning of the input orders. Those tuples had the following structure:
* A route to do.
* The vehicle assigned for the route.
* The number of orders served by that route. 