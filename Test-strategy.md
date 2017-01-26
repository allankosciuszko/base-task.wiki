### Assumptions
- Desktop browsers

### Functional tests
- more than 1 window opened  on the same draft 
- drafts with local attachments?
- all fields/parameters of a message saved?
   - cc x many 
   - bcc x many
   - tags x many
- check timezones vs expiration times - if saved just before a flight to Sydney after arrival and sync of local time on a laptop,  will e-mail be restored? 
- different languages encodings - be sure if can save and restore correctly email content in various languages?
- saving/restoring drafts for different contacts
- saved notification - check date/time format for different regional settings
- supported languages? - Should notification messages be translated? 
- logout/login and continue draft 

- option 1
	- cache objects cleared after e-mail sent?
	- how handle local attachments?
	- a situation when we exceed local storage limit?
	- a situation when a browser doesn't support local storage.

- option 2
	- db entries expiration
		- attachments are also flushed?	
	- max size of local attachments
	- check different attachments types 

### Cross browser tests
|  **Browser** | **Version** | **JS Errors ?** | **STATUS** |
|  :------ | ------ | ------ | ------ |
|  Edge  | latest |  |  |
|  Firefox | latest |  |  |
|  Chrome | latest |  |  |
|  IE  | 11 |  |  |
|  IE | 10 |  |  |
|  Safari/OSX | latest |  |  |

* check usage of browsers above and update 

### Performance tests
- option2 
	- a case with attachments
	- a case with no attachments

### UI reliability tests
- option 2 
 - how browsers behave if backend:
		- is slow
		- down, returns 500 response 
	

### Infrastructure tests
- option 2
	- cross domain requests ?
	- check limits of max uploading file e.g ``upload_max_filesize`` on Nginx
	- check headers returned by backend e.g. cache-control - affects often IE browsers 
	- does our infrastructure scale backend instances when required ?
	- geolocation tests ?  - because possible DNS glitches

### Security tests 
- option 1
	- 	XSS - is it possible to save JS code and execute it when restoring?
- option 2 
	- check if backend endpoint requires authorization
	- check if only HTTPS enabled for endpoint

### Automated tests
- Functional UI tests 
- Continuous tests on LIVE?

- Option 2
 - API integration tests
	 - save -> restore
	 - check if expired elements are removed


### Monitoring
- option 1
	- js monitoring
- option 2 
	- js monitoring
	- backend monitoring

### Pact tests 
* option 2 
   * pacts tests between UI client and backend


### Analytics tests 
- Measure saved drafts vs sent emails from restored drafts.
- Measure Lost emails
  

