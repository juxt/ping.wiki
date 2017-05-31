# Welcome to the ping wiki!

### Current implementation status

#### server 
* running on port 3000 with 2 initial routes:
  1. index  -> schedules and starts a new job, and serves index.html as [yada](https://github.com/juxt/yada) resource
  2. events/events -> registers new channel and sends current history to client; this link is used by the client to listen to the events;
* uses [tick](https://github.com/juxt/tick) to set the time intervals for the scheduled jobs
* the job: 
  1. calls a diagnose server (currently a mock)
  2. parses the response
  3. builds the update for the client and stores it into local history (currently an atom)
  4. sends the update on all the tapped channels 
* ping interval and initial history size are configured in config.edn

#### client 
* displays a table with 2 columns: "status time collection" and "status"

### What is left (besides refactoring)

* implement a progress wheel/bar to be displayed at client startup until the history is fetched

### Ideas for future phases

* implement history to use Datomic instead of atoms
* replace mocked diagnose server with a real one
* enhance diagnose parser with more functionality
