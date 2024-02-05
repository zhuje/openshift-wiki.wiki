# Monitoring Plugin 
[https://github.com/openshift/monitoring-plugin](https://github.com/openshift/monitoring-plugin)

# Monitoring in OpenShift 
![monitoring-overview](https://github.com/zhuje/openshift-wiki/assets/59589720/5b312e00-84f8-4a43-b47f-f025d2bb28d3)
**Source:** [https://docs.openshift.com/container-platform/4.10/monitoring/monitoring-overview.html](https://docs.openshift.com/container-platform/4.10/monitoring/monitoring-overview.html)

# Notes About the Code 
### Test the Console Monitoring Pages Locally
I experimented a bit more and discussed more on that other thread. To summarize, currently we have two ways to test the console monitoring pages locally.
If you are working on the monitoring-plugin codebase:
1. `cd` to monitoring-plugin root dir
2. Run `yarn start` in one terminal
3. Start docker
4. Run `yarn start-console` in a second terminal

### If you are working on the console codebase:
1. `cd` to monitoring-plugin root dir
2. Run yarn start in one terminal
3. `cd` to console root dir
4. Run `./bin/bridge -plugins` "monitoring-plugin=http://localhost:9001/"<br/>

In either case, the console will then be running locally at http://localhost:9000/
For our team, the first method is normally better because compile times are much faster.
For the console team, currently the second method is the most convenient. It would be good to streamline this, but not sure how best to do that.<br/>

Alternatively, use a docker image of the monitoring plugin and point the bridge there. 

### React-Redux Setup in Monitoring Plugin 
[Redux](https://redux.js.org/) 

#### Dispatch 
<img width="2542" alt="DISPATCH" src="https://github.com/zhuje/openshift-wiki/assets/59589720/e8136b4b-a485-43bf-a2b6-d6377fc67877">

**Figure 1.** Files used to dispatch/update information in the store.  

1) Initiate dispatch from component. The component is manipulating an array so we need to pass the `index` to specify which index to update. 
2) This is the file that declares available actions. 
3) The definition of the action. 
4) The store that holds the 'queryBrowser' global state. The 'queryBrowser' object doesn't have a strictly defined model/schema so you can dynamically add more attributes. 

#### Observe 

<img width="2544" alt="OBSERVE" src="https://github.com/zhuje/openshift-wiki/assets/59589720/cc3936a0-1c09-4763-9483-2d9c174ecd4d">

**Figure 2.** Files used to observe information in the store. 

1) Observe the store by using observe.getIn[<path-to-value>]. The <path-to-value> is drilling into an object to extract a specific value in this case `observe.getIn[['queryBrowser', 'queries', index, 'isEnabled']]` means we're drilling into this object `queryBrowser: { queries: [{isEnabled: boolean}] }` to get the boolean value.  
2) This is the object in the store we're observing. 
