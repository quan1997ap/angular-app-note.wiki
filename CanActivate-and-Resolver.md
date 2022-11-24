https://stackoverflow.com/questions/46838455/trying-to-understand-difference-between-canactivate-and-resolver

**CanActivate** is a router guard that is executed to check if the router should navigate to the route and the **Resolver** is a data provider, that fetch data for the component before the router starts navigation. 
So, because you are trying to fetch data, you should use a **Resolver** and not a Guard.