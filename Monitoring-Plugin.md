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