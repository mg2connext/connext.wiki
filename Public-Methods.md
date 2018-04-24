# Public Methods & Properties

ConneXt has a list of public methods that you can use:


## CloseTemplates()

Method closes all Connext templates (modals, inlines, paywalls, info-boxes and etc.)
<pre>
Connext.CloseTemplates()
</pre>
Doesn’t have a response


## Run() 

Method runs Connext initialization, if initCondition is false
<pre>
Connext.Run()
</pre>
Doesn’t have a response


## DisplayName

Property returns display name of plugin  - ‘ConneXt’
<pre>
Connext.DisplayName
</pre>

**Response structure:**
<pre>
<b>"ConneXt"</b>

<i>Type: STRING
Can be null: NO</i>
</pre>

## GetOptions()

This method returns Connext initialization options merged with default options of a plugin
<pre>
Connext.GetOptions()
</pre>

**Response structure:** 
<pre>
attr:"set1"          				// see details
authSettings:attr    				// see details
auth0Lock:{}
domain:"mg2-example-prod.auth0.com"
configCode:"MG2CONFIGCODE" 			// see details
configSettings:  				// see details
currentMeterLevel:2	                        // current MeterLevelId. This value is filling during connext workflow
debug:false				        // see details
deviceId:"1d0b5ab788f2ea9adeed334807dcd9c5" 	// Id of current Device calculated based of fingerprinting logic
environment:"prod"				// see details
integrateFlittz:false			        // see details
onAuthorized:ƒ ()				// one of callbacks of events. See details
onHasAccess:ƒ ()				// one of callbacks of events. See details
onHasAccessNotEntitled:ƒ ()		        // one of callbacks of events. See details
onHasNoActiveSubscription:ƒ ()		        // one of callbacks of events. See details
onInit:ƒ ()				        // one of callbacks of events. See details
onLoggedIn:ƒ ()				        // one of callbacks of events. See details
onNotAuthorized:ƒ ()			        // one of callbacks of events. See details
settingsKey:null				// see details
silentmode:false				// see details
siteCode:"demo"				        // see details
onAccessGranted: ƒ (e)			        // events that are set up on initialization of plugin
…					
</pre>

## GetVersion()

This method returns version of a plugin
<pre>
Connext.GetVersion()
</pre>

**The response structure:**
<pre>
<b>"1.12.3"</b>

<i>Type: STRING
Can be null: YES</i>
</pre>

## GetActualZipCodes()

Method returns Zip code. For the logged out users this is a zip code calculated by IP. For the logged in users this is a code from the account services. 
<pre>
Connext.Storage.GetActualZipCodes()
</pre>

**The response structure:**
<pre>
<b>["00000"]</b>

<i>Type: ARRAY
Can be null: YES<i>
</pre>

## GetArticlesLeft()

Method returns a number of articles before the paywall. 
<pre>
Connext.Storage.GetArticlesLeft()
</pre>

**The response structure:**
<pre>
<b>1 / "unlimited"</b>

<i>Type: INT/STRING
Can be null: YES</i>
</pre>
**Note:** This object can be number or string


## GetCampaignData()

This method returns campaign object. 
<pre>
Connext.Storage.GetCampaignData()
</pre>
**The Response structure**
<pre>
<i>Type: OBJECT
Can be null: YES</i>
</pre>

## GetConfigCode()

This method returns the code of a currently used configuration 
<pre>
Connext.Storage.GetConfigCode()
</pre>
**The response structure:**
<pre>
<b>"CONFIGCODE"</b>

<i>Type: STRING
Can be null: NO</i>
</pre>

## GetConnextPaywallCookie()

This method returns ‘true’ if the paywall was displayed at least once. 
<pre>
Connext.Storage.GetConnextPaywallCookie()
</pre>
**The response structure:**
<pre>
<b>"true"</b>

<i>Type: STRING
Can be null: YES</i>
</pre>

## GetCurrentConversationArticlesCount()

This method returns an amount of viewed articles of a currently used conversation
<pre>
Connext.Storage.GetCurrentConversationArticlesCount()
</pre>

**The response structure:**
<pre>
<b>5</b>

<i>Type: INT
Can be null: YES</i>
</pre>

## GetCurrentConversation()

This method returns an object of a currently used conversation. 
<pre>
Connext.Storage.GetCurrentConversation()
</pre>

**The Response structure**
<pre>
<i>Type: OBJECT
Can be null: YES</i>
</pre>

## GetCurrentConversations()

This method returns current conversations for each meter level.  
<pre>
Connext.Storage.GetCurrentConversations()
</pre>

**The Response structure:**
<pre>
<b>{
        Free: ConversationObject,
        Metered: ConversationObject,
        Premium: ConversationObject,
}</b>

<i>Type: OBJECT
Can be null: YES</i>
</pre>
**NOTE:** Each of these objects (free, metered and premium) can be null. 


## GetCurrentMeterLevel()

This method returns current meter level id. 
<pre>
Connext.Storage.GetCurrentMeterLevel()
</pre>

**The Response structure:**
<pre>
<b>1</b>
  
<i>Type: INT
Can be null: YES</i>
</pre>
**NOTE:** 1 – free, 2 – metered, 3 – premium


## GetJanrainUser()

This method returns info about a Janrain user.
<pre>
Connext.Storage.GetJanrainUser()
</pre>

**The Response structure:**
<pre>
<b>{
        displayName:"Keath"
        email:"xtest187@mailinator.com"
        uuid:"ab53d0f8-c366-4e42-9673-b5e9024493b1"
}</b>

<i>Type: OBJECT
Can be null: YES</i>
</pre>


## GetLastPublishDate()

This method returns a date of the latest publish.
<pre>
Connext.Storage.GetLastPublishDate()
</pre>

**The Response structure:**
<pre>
<b>"2018-03-27T12:43:13-04:00"</b>

<i>Type: STRING
Can be null: NO<i>
</pre>


## GetLocalConfiguration()

This method returns a configuration object from the local storage.
<pre>
Connext.Storage.GetLocalConfiguration()
</pre>

**The Response structure:**
<pre>
<i>Type: OBJECT
Can be null: NO<i>
</pre>


## GetRegistrationType()

This method returns an id of a current registration type
<pre>
Connext.Storage.GetRegistrationType()
</pre>

**The Response structure:**
<pre>
<b>2</b>

<i>Type: INT
Can be null: YES</i>
</pre>


## GetSiteCode()

This method returns a code of the site.
<pre>
Connext.Storage.GetSiteCode()
</pre>
**The Response structure:**
<pre>
<b>'DEMO'</b>

<i>Type: STRING
Can be null: NO</i>
</pre>

## GetUserData()

This method returns data about a user from the account services.
<pre>
Connext.Storage.GetUserData()
</pre>

**The Response structure**
<pre>
<i>Type: OBJECT
Can be null: YES</i>
</pre>


## GetUserProfile()

This method returns data about a user from the authentication system.
<pre>
Connext.Storage.GetUserProfile()
</pre>

**The Response structure**
<pre>
<i>Type: OBJECT
Can be null: YES</i>
</pre>


## GetUserState()

This method returns current user status from the authentication system.
<pre>
Connext.Storage.GetUserState()
</pre>

**The Response structure:**
<pre>
<b>"Logged In"</b>

<i>Type: STRING
Can be null: NO</i>
</pre>
