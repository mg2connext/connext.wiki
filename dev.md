ConneXt Documentation Dev
* (branch release documentation from it)*
- [Installation](#installation)
	- [Initializing](#initializing)
- [Options](#options)
	- [siteCode](#sitecode)
	- [configCode](#configcode)
	- [silentmode](#silentmode)
	- [environment](#environment)
	- [attr](#attr)
	- [settingsKey](#settingskey)
	- [authSettings](#authsettings)
	- [runSettings](#runsettings)
	- [integrateFlittz](#integrateflittz)
	- [debug](#debug)
	- [PublicEventHandlers](#publiceventhandlers)
	- [articleIdProvider](#articleIdProvider)
- [Public Methods & Properties](#public-methods--properties)
	- [CloseTemplates()](#closetemplates)
	- [Run()](#run)
	- [DisplayName](#displayname)
	- [GetOptions()](#getoptions)
	- [GetVersion()](#getversion)
	- [GetVersionInfo()](#getversioninfo)
	- [GetABTestCookie()](#getabtestcookie)
	- [SetABTestCookie()](#setabtestcookie)
	- [GetSessionLogs(n)](#getsessionlogsn)
	- [StartTracing()](#starttracing)
	- [StopTracing()](#stoptracing)
	- [ClearUser()](#clearuser)
	- [GetActualZipCodes()](#getactualzipcodes)
	- [GetUserZipCodes ()](#getuserzipcodes)
	- [GetArticlesLeft()](#getarticlesleft)
	- [GetCampaignData()](#getcampaigndata)
	- [GetConnextPaywallCookie()](#getconnextpaywallcookie)
	- [GetCurrentDynamicMeterViewCount()](#getcurrentdynamicmeterviewcount)
	- [GetCurrentConversationViewCount()](#getcurrentconversationviewcount)
	- [GetCurrentConversation()](#getcurrentconversation)
	- [GetCurrentConversations()](#getcurrentconversations)
	- [GetCurrentMeterLevel()](#getcurrentmeterlevel)
	- [GetLastPublishDate()](#getlastpublishdate)
	- [GetLocalConfiguration()](#getlocalconfiguration)
	- [GetRegistrationType()](#getregistrationtype)
	- [GetSiteCode()](#getsitecode)
	- [GetUserData()](#getuserdata)
	- [GetUserProfile()](#getuserprofile)
	- [GetUserState()](#getuserstate)
	- [GetViewedArticles()](#getviewedarticles)
	- [Logout](#logout)
	- [USER_STATES](#userstates)
- [Events](#events)
	- [How to use](#how-to-use)
	- [List of event groups](#list-of-event-groups)
	- [onAnyLoadEvents](#onanyloadevents)
	- [onAnyActionEvent](#onanyactionevent)
	- [onAnyAccountStatusEvent](#onanyaccountstatusevent)
	- [onAnyIPAccessEvent](#onanyipaccessevent)
	- [onAnyActivationEvent](#onanyactivationevent)
	- [onAnyLoginTemplateEvent](#onanylogintemplateevent)
	- [onAnyNewsletterEvent](#onanynewsletterevent)
	- [onAnyRegistrationEvent](#onanyregistrationevent)
- [Other requirements](#other-requirements)
	- [HTML Templates Requirements](#html-templates-requirements)
- [How to](#how-to)
	- [Not reset viewed articles count](#not-reset-viewed-articles-count)
	- [Show Connext debug panel](#show-connext-debug-panel)
	- [Delay Connext start](#delay-connext-start)
	- [Integrate with Flittz](#integrate-with-flittz)
	- [Integrate with 3rd party Account service](#integrate-with-3rd-party-account-service)
	- [Integrate with Newsletter widget](#integrate-with-newsletter-widget)
	- [Setup Activation flow](#setup-activation-flow)
- [OBJECTS DETAILS](#objects-details)
	- [Action](#action)
	- [Conversation](#conversation)
	- [Campaign](#campaign)
	- [Segment](#segment)
	- [Rule](#rule)
	- [DynamicMeter](#dynamicmeter)
	- [Client](#client)
	- [Site](#site)
	- [Settings](#settings)
	- [AllowedIPlistSets](#allowediplistsets)
	- [Configuration](#configuration)
	- [UserProfile](#userprofile)
	- [UserData](#userdata)

# Installation

## Initializing

The initialization code should be executed when content of the page is loaded.
To get code of initialization connext  contact please with your project manager.

Here is an example of initialization object:

````javascript
	
			siteCode: SITECODE,
			configCode: CONFIGCODE,
			environment: ENVIRONMENT,
			attr: ATTR, // not required, verify with MG2 whether need to define it
			settingsKey: KEY, // not required, verify with MG2 whether need to define it
			debug: false, // not required, set to true if you want to show debug panel and enable console logging
			integrateFlittz: false, // not required, set to true if you want to integrate with Flittz easily
			silentmode: false, // not required, define it for a special mode, waiting till someone will manually start Connext with 'Connext.Run();'
			authSettings: {	// not required, define it for 3rd party account services, see more details under authSettings description below
				auth0Lock: AUTH0_LOCK_OBJECT,
				domain: DOMAIN
			},
			runSettings: {	// not required, define it for promise resolve based Connext start
				runPromise: PROMISE_OBJECT,
				runOffset: 0,
				onRunPromiseResolved: function() {
					console.info('Promise resolved')
				},
				onRunPromiseRejected: function() {
					console.info('Promise rejected');
				}
			},	
			//below section of callbacks is not required, you can leave any of that callback
			publicEventHandlers: {
				onInit: function (e) { },
				onMeterLevelSet: function (e) {
					console.info('onMeterLevelSet.Callback', e);
				},
				NameOfEvent: function (e) {
					//some JS code
				},
			},
			articleIdProvider: function {		//not required, provide on SPA sites with url parameters or anchor based routing
				return UNIQUE ID OF ARTICLE (STRING);
			}
````

# Options

In the example below you can see that comma-separated as a JS-object should (Options object) be passed to Connext Init method, it should be comma-separated as a JS-object. Options object has the following properties:

## siteCode

*Version added: 1.0*

This is your siteCode which will be provided by your Project Manager. Site code is required: if it is not included or invalid, Connext will not initialize.

## configCode

*Version added: 1.0*

This is the configuration code that will be used to get all your settings from the Admin. You can get a list of your configCodes by logging into the Admin and clicking on ‘Configurations’  tab.

## silentmode

*Version added: 1.0*

Not required. Default: false. If Silent Mode is true Connext will not be initialized until you run method "Connext.Run()"

## environment

*Version added: 1.0*

Not required. Default: prod. This option sets current environment. If these options aren't set plugin will try to find environment in the Site URL. If it is not found in the Site URL-  'prod' will be set by default. Environment determines current DB and admin site. Environments:


*	'stage' (site- stage-CLIENT-admin.mg2connext.com)
*	'prod' (site- CLIENT-admin.mg2connext.com)

## attr

*Version added: 1.3*

Not required. This option sets up current attributeSet. If you have one configuration for a number of sites, you can set dynamic variables (attributes) in your templates. This code indicates which value should be used for the attribute on a particular site. If the parameter is not specified, ConneXt will use a default attribute value.

## settingsKey

*Version added: 1.3*

Not required. This option indicates a specific system settings for a particular site. (In case if you use only one siteCode to set up a number of other sites and these sites use different system settings (ex. different account services), this parameter determines which settings should be used

## authSettings

*Version added: 1.7*

Not required. This option is required only if you want to use 3rd party Account service to manage Authentication/Authorization on Connext (for example Auth0)

We are setting here 2 parameters:
*	auth0Lock – Instance of Auth0Lock component. Will provide the ability to trigger from Connext initialized on a page customized lock component.
*	domain – (string) Domain of auth0 instance. Example – ‘mg2-connext-dev.auth0.com’. It can be found in auth0 admin’s page. (https://manage.auth0.com)

**Important!** In order to support Auth0 SSO and Lock component both auth0Lock and domain parameters must be passed.


## runSettings 

*Version added: 1.10*

Not required. This option exposes specific settings to run the plugin.

We are setting 4 parameters here:

*	runPromise –  third-party Promise object, based on which Resolve/Reject Connext should start.
It is supposed to be used if we want Connext to start after any initial process finished;
*	onRunPromiseResolved –  callback, which is called when runPromise is Resolved (by default internally Connext.Run() is executed).
*	onRunPromiseRejected – callback, which is called when runPromise is Rejected;
*	runOffset - time offset in milliseconds after which Connext will run in any case (in case if Promise for some reason did not finish its work);

**NOTE**: default runOffset is equal to 5000 ms.

**NOTE**: In case if Connext was already initialized based on runPromise Resolved (before runOffset happened), and then we try to initialize it after runOffset, Connext will NOT be initialized twice.

**NOTE**: in case if we have runOffset we will call to function Connext.Run even if we don't have runPromise.

## integrateFlittz

*Version added: 1.10*

Not required. This option allows to integrate with Flittz. 

## debug

*Version added: 1.0*

This enables or disables debugging in the console. This should only be turned on if there are any issues, since logging in the console can decrease performance.

**NOTE**: This is only for the debug messages, all errors and exceptions are displayed in the console regardless of this setting.


## PublicEventHandlers

*Version added: 1.15*

A list of handlers of events. That option allows to subscribe on any public event (including the Context events). Connext is catching native JS events on “document” object.

Example of initialization code:

````javascript
	$(document).ready(function () {
		var mg2Connext = Connext.init({
			siteCode: SITECODE,
			configCode: CONFIGCODE,   	
			publicEventHandlers: {
				NameOfEvent: function (eventData) {
					//js code
				},
				onInit: function (e) { },
				onMeterLevelSet: function (e) {
					console.info('onMeterLevelSet.Callback', e);
				},
			}
		});
	});
````

Example of event trigger:

````javascript
	//for old versions of browsers  
	//https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/dispatchEvent
	//https://developer.mozilla.org/en-US/docs/Web/API/Event
	var event = document.createEvent('Event');
	event.initEvent('EventName', eventData, true);

	//for new version of browser 
	var event = new Event('EventName');
	document.dispatchEvent(event);
````

## articleIdProvider

*Version added: 2.7*

To run Connext on SPA site with URL parameters / anchor / JS variable based routing, provide function that will return unique Id of article (string). Returned value will be used for viewed articles history filling.

# Public Methods & Properties

ConneXt has a list of public methods that you can use:

## CloseTemplates()

Method closes all Connext templates (modals, inlines, paywalls, info-boxes and etc.)

	Connext.CloseTemplates()

Doesn’t have a response

## Run() 

Method runs Connext initialization, if initCondition is false

	Connext.Run(runReason)

Doesn’t have a response

runReason: string, optional <br>
Version added: 1.15. <br>
Message with reason of calling Run method.

Example:

	Connext.Run(“Authentication status has changed”)

## DisplayName

Property returns display name of plugin  - ‘ConneXt’

	Connext.DisplayName

**Response structure:** 

	"ConneXt"

	Type: STRING
	Can be null: NO

## GetOptions() 

This method returns Connext initialization options merged with default options of a plugin

	Connext.GetOptions()

**Response structure:** 

<pre>
	<code>
		Attr:"set1"          				// see <a href="#attr">details</a>
		ConfigCode:"MG2CONFIGCODE" 			// see <a href="#configcode">details</a>
		ConfigSettings: object 					// see <a href="#settings">details</a>
		CurrentMeterLevelId:2	//current MeterLevelId. This value is filling during connext workflow
		Debug:false				// see <a href="#debug">details</a>
		Environment:"prod"				// see <a href="#environment">details</a>
		IntegrateFlittz:false			// see <a href="#integrateflittz">details</a>
		SettingsKey:null				// see <a href="#settingskey">details</a>
		Silentmode:false				// see <a href="#silentmode">details</a>
		SiteCode:"demo"				// see <a href="#sitecode">details</a>
		PublicEventHandlers: {onNotAuthorized: ƒ, onAuthorized: ƒ} //see <a href="#PublicEventHandlers">details</a>
	</code>
</pre>

## GetVersion()

This method returns version of a plugin

	Connext.GetVersion()

The response structure: 

	“Version: 2.2”

	Type: STRING
	Can be null: YES

## GetVersionInfo()

This method returns system version and build number of a plugin

	Connext.GetVersionInfo()

The response structure: 

	“Version: 2.2, Build: V.2.2-20190228.2”

	Type: STRING
	Can be null: YES


## GetABTestCookie()

This method returns the content of a “ABTestCookie” cookie, that we can setup using SetABTestCookie()

	Connext.GetABTestCookie()

The response structure: 

	“ABTestCookieContent”

## SetABTestCookie()

This method sets the content of “ABTestCookie”

	Connext.SetABTestCookie(value)

The response structure: 

	“ABTestCookieContent”

Doesn’t have a response

value: string – the content of cookie


## GetSessionLogs(n)  

Function argument:  INT, not required – count of rows. 

This method returns plugin’s logs.  If argument is null – method returns all logs. The first row in response is metadata of user. 

	`Connext.Logger.GetSessionLogs(1)`

The response structure: 

	["USER META:{"deviceType":"Desktop","OS":"windows","…6546020525649cb926d68a333","currentMeterLevel":2}", "12:4:33.166 || ConneXt >>>> DEBUG <<<<< AppInsight…ooting-in-fairhill-20170914.html","attr":"set1"}]"]

	Type: ARRAY
	Can be null: YES


## StartTracing()  

This method starts writing logs in console. 

	Connext.Logger.StartTracing()

Doesn’t have a response

## StopTracing()  

This method stops writing logs in console. 

	Connext.Logger.StopTracing()

Doesn’t have a response


## ClearUser()  

This method clears data about current user in local storage and cookies. 

	Connext.Storage.ClearUser()

Doesn’t have a response

## GetActualZipCodes()

Method returns array of  zip codes. For the logged out users this is a zip code calculated by IP. For the logged in users this is a code from the account services. 

	Connext.Storage.GetActualZipCodes()

The response structure: 

	["00000"]
	Type: ARRAY
	Can be null: YES

## GetUserZipCodes ()

Method returns array of  zip codes (one for each subscription). Returns NULL for logged out users and for users without subscriptions. 

	Connext.Storage.GetUserZipCodes()

The response structure: 

	["00000"]
	Type: ARRAY
	Can be null: YES

## GetArticlesLeft()

Method returns a number of articles before the paywall. 

	Connext.Storage.GetArticlesLeft()

The response structure:

	1 / “unlimited”
	Type: INT/STRING
	Can be null: YES
	Note: This object can be number or string

## GetCampaignData()

This method returns campaign object. 

	Connext.Storage.GetCampaignData()

The [Response structure](#campaign)

	Type: OBJECT
	Can be null: YES

GetConfigCode()

This method returns the code of a currently used configuration 

	Connext.Storage.GetConfigCode()

The response structure:

	"CONFIGCODE"
	Type: STRING
	Can be null: NO

## GetConnextPaywallCookie()

This method returns ‘true’ if the paywall was displayed at least once. 

	Connext.Storage.GetConnextPaywallCookie()

The response structure:

	"true"
	Type: STRING
	Can be null: YES

## GetCurrentDynamicMeterViewCount()

This method returns count of viewed articles in current meter level. 

	Connext.Storage.GetCurrentDynamicMeterViewCount()

The response structure:

	2
	Type: INT
	Can be null: YES

## GetCurrentConversationViewCount()

This method returns count of viewed articles in current conversation. 

	Connext.Storage.GetCurrentConversationViewCount()

The response structure:

	2
	Type: INT
	Can be null: YES

## GetCurrentConversation()

This method returns an object of a currently used conversation. 

Connext.Storage.GetCurrentConversation()

The [Response structure](#conversation)

	Type: OBJECT
	Can be null: YES

## GetCurrentConversations()

This method returns current conversations for each meter level.  

	Connext.Storage.GetCurrentConversations()

The Response structure:

<pre><code>
Free: <a href="#conversation">ConversationObject,</a>
Metered: <a href="#conversation">ConversationObject,</a>
Premium: <a href="#conversation">ConversationObject,</a>


Type: OBJECT
Can be null: YES
</code></pre>

NOTE: Each of these objects (free, metered and premium) can be null.

## GetCurrentMeterLevel()

This method returns current meter level id.

	Connext.Storage.GetCurrentMeterLevel()

The Response structure

	1  
	Type: INT
	Can be null: YES

NOTE: 1 – free, 2 – metered, 3 – premium


## GetLastPublishDate()

This method returns a date of the latest publish.

	Connext.Storage.GetLastPublishDate()

Response structure

	Mon Jun 10 2019 12:41:05 GMT+0300 (Moscow Standard Time)
	Type: Date
	Can be null: NO


## GetLocalConfiguration()

This method returns a configuration object from the local storage.

	Connext.Storage.GetLocalConfiguration()

The [Response structure](#configuration)

	Type: OBJECT
	Can be null: NO


## GetRegistrationType()

This method returns an id of a current registration type

	Connext.Storage.GetRegistrationType()

The Response structure

	2
	Type: INT
	Can be null: YES


## GetSiteCode()

This method returns a code of the site.

	Connext.Storage.GetSiteCode()

The Response structure

	‘DEMO’
	Type: STRING
	Can be null: NO

## GetUserData()

This method returns data about a user from the account services.

	Connext.Storage.GetUserData()

The [Response structure](#userdata)

	Type: OBJECT
	Can be null: YES

## GetUserProfile()

This method returns data about a user from the authentication system.

	Connext.Storage.GetUserProfile()

The [Response structure](#userprofile)

	Type: OBJECT
	Can be null: YES


## GetUserState()

This method returns current user status from the authentication system.

	Connext.Storage.GetUserState()

The Response structure:

	"Logged In"
	Type: STRING
	Can be null: NO


## GetViewedArticles()

This method returns array of hashes of URLs of articles, which was already viewed in current conversation

	Connext.Storage.GetViewedArticles()

The Response structure:

	["b211dcf06ce5a51aa047cce7981463ad", "f193c330e88cd4236705856a36d5d293", "dbd569feee6cdde00f04cfbc76cf6da5"]
	Type: ARRAY
	Can be null: YES

## Logout

This method is  logout a user.

*Added in 2.5 version*

> Connext.Logout()


## USER_STATES

This object contains all available types of state of user. It can be used for custom auth system.

	Connext.USER_STATES

The object structure:

````
	{
		LoggedIn:"Logged In",
		NoActiveSubscription:"No Active Subscription",
		NotLoggedIn:"Logged Out",
		Subscribed:"Subscribed",
		SubscribedNotEntitled:"Subscribed Not Entitled"
	}
	Type: Object
	Can be null: NO
 
````


# Events

## How to use 

All event listeners in Connext are defined as callback functions in Init method. Every event returns an event argument with the event specific data. 
To subscribe to event using callbacks the specific code should be under appropriate callback function.

See example

````javascript

	var mg2Connext = Connext.init({
		siteCode: 'XX',
		configCode: 'CFG1',
		publicEventHandlers: {
			onActionShown: function(e){
				var nativeEventDetails = e; // data of native JS event
				var customDetails = e.detail;  // custom data of event
				// listener’s code goes here
			},
			AnyEventName: function (e) {
				// listener’s code goes here
			},
		},
	});

````
Connext fires events through HTML document object. A consumer can choose any option to listen Connext events, what is more preferable. To subscribe to the event using document object a specific code should be under appropriate document.addEventListener () function. See the example:

````javascript

	document.addEventListener("Connext_event_name",function(e){ 
		var nativeEventDetails = e; // data of native JS event
		var customDetails = e.detail;  // custom data of event 
		// listener’s code goes here
	})

````

> Each callback function of the events gets event object with parameters:
<pre><code>
{
    Aui: string //Anonymous User Id
    AuthSystem: AUTHSYSTEM, //mg2, auth0, janrain, custom
    AuthProfile: AuthProfileModel
    MG2AccountData: details,
    CampaignId: number,
    CampaignName: string,
    Config: [ConfigPublicModel](#configuration),
    Conversation: ConversationModel,
    EventData: determinate for each event type,
    MeterLevelId: number,
    MeterLevel: string,  //"Metered | Free | Premuim"
    MeterLevelMethod: string , //Default or Dynamic
}
</code></pre>

## List of event groups

The event group works the same as simple event, but it fires every time when any event of this group is triggered. The argument of a group event is similar to the argument of a simple event that triggers a group event.

## onAnyLoadEvents

List of triggers:<br>

* [onInit](#oninit)
* [onRun](#onRun)
* [onDynamicMeterFound](#onDynamicMeterFound)
* [onMeterLevelSet](#onMeterLevelSet)+
* [onCampaignFound](#onCampaignFound)
* [onConversationDetermined](#onConversationDetermined)
* [onConversationExpired](#onConversationExpired)
* [onAdblockFound](#onAdblockFound)
* [onFinish](#onFinish)
* [onActionNotFound](#onActionNotFound)
* [onConversationNotFound](#onConversationNotFound)
* [onLoadError](#onLoadError)
* [OnViewsAutoReset](#OnViewsAutoReset)
  *version added: 2.5
  * [onABCookieSet](#onABCookieSet)
  * [onABCookieFail](#onABCookieFail)
  
#### onRun 

*version added: 1.10*

**EventGroup:** onAnyLoadEvent,

This event fires every time when function Connext.Run() is called

@ EventData 

*	 Reason – string

> Availible resons:

````javascript
RunReasons = {
    ActivationSuccess: 'Activation success',
    RepeatedInit: 'Repeated init',
    RunSettingsPromise: 'Run settings promise',
    RunSettingsTimeout: 'Run settings timeout',
    Login: 'User login',
    Logout: 'User logout',
    Init: 'Default init flow'
};
````

@EventData example

	EventData: “User status has changed”


#### onFinish 

*version added: 1.10*

**EventGroup:** onAnyLoadEvent,

This event fires when Connext finished work 

@ EventData – {
	Location:{
		IpAddress: string;
		ContinentCode: string;
		CountryCode: string;
		State: string;
		City: string;
		Zip?: string;
		Lat: any;
		Long: any;
	}
}


#### onInit

*version added: 1.0*

**EventGroup:** onAnyLoadEvent,

Fired after Plugin was initialized successfully

@ EventData

*	Null - No event arguments

You can either listen to this event or add some custom code to the event call back on Init function

#### onMeterLevelSet

*version added: 1.0*  

**EventGroup:** onAnyLoadEvent,

This event fires in case of success or fail of the Dynamic Meter Level determination

@ EventData

*	Method: a unique identifier for an action
*	Level: type of action shown
*	Rule: (optional) passed rule

@ EventData example:
<pre><code>
{
"Method": "Dynamic", // Values: Default | Dynamic
"Level": 2      	// Values: 1 | 2 | 3; (1 - free, 2 - metered, 3 - premium),
"Rule": <a href="#rule">object</a>,   // value defined only for ‘Dynamic’  method
}
</code></pre>

#### onDynamicMeterFound

*version added: 1.0*

**EventGroup:** onAnyLoadEvent,

Fired after the Dynamic meter was found locally or received from the server

@ EventData

*	Current dynamic meter name

@ EventData example

	EventData: “QA_DynamicMeter”   	// dynamic meter name  

#### onCampaignFound 

*version added: 1.0*

**EventGroup:** onAnyLoadEvent,

Fired after the Campaign configuration is found locally or received from the server

@ EventData

*	Current Campaign object

@ EventData [example](#campaign)

#### onConversationDetermined

*version added: 1.0*

**EventGroup:** onAnyLoadEvent,

Fired when conversation is found

@ EventData

*	Current Conversation data object

@ EventData [example](#conversation)

#### onConversationExpired

*version added: 1.17*

**EventGroup:** onAnyLoadEvent,

Fired when conversation is expired

@ EventData

*	Reason – string – reason of expiration, 
*	Conversation – [object](#conversation) -  expired conversation data object
*	NextConversation – [object](#conversation) -  expired conversation data object
*	(*New*) ArticleCountReset - string

#### onConversationNotFound
*version added: 2.2*

**EventGroup:** onAnyLoadEvent,

Fired when conversation was not found

@ EventData 
*  Current dynamic meter name

EventData example:

<pre> “Metered”   // current dynamic meter name  </pre>

#### onLoadError 
*version added: 2.2*

**EventGroup**: onAnyLoadEvent

Fired when any loading error occured

@ EventData

*	ErrorMessage: “Error message text …”

@ EventData example

<pre>{ ErrorMessage: “Error message” } </pre>

#### onActionNotFound
*version added: 2.2*

**EventGroup**: onAnyLoadEvent

Fired when not one action does not satisfy the conditions

@ EventData 
* Current conversation Id

 EventData example
 
<pre>10043</pre>



#### onViewsAutoReset
*version added: 2.2*

**EventGroup**: onAnyLoadEvent

Fired when views reset using ResetOnDay and ResetFrequency options

@ EventData
*	ResetOnDay – day of month
*	ResetFrequency – month that can be devided by 12 (1, 2, 3, 4, 6, 12)

@ EventData example
<pre>
{
	ResetOnDay: 5
	ResetFrequency: 2
}  </pre>


#### onABCookieSet
*version added: 2.5*

**EventGroup**: onAnyLoadEvent

Fired when AB Cookie set

@ EventData

*	Value – set value

@ EventData example
<pre>
	{
		Value: 'Test'
	}
</pre>

#### onABCookieFail
*version added: 2.5*

**EventGroup**: onAnyLoadEvent

Fired when AB Cookie is not set.

@ EventData

*	error


#### onAdblockFound 

*version added: 1.17*

**EventGroup:** onAnyLoadEvent,

Fired every time when plugin find the ad block extension. 

@ EventData:  null

## onAnyActionEvent

*version added: 1.17*
	
List of triggers:<br>

onActionShown, 
onActionClosed, 
onButtonClick, 
onNewsdayButtonClick, 
onPaywallShown, 


#### onActionShown 

*version added: 1.0*

**EventGroup:** onAnyActionEvent,

Fired every time the modal/banner/inline/paywall appears on the screen

@ EventData

*	Current Action data object

````javascript
{
	ActionType: "Banner",
	ActionTypeId: 1,
	ArticlesViewed: 5,
	Description: "",
	Name: "not auth",
	Order: 1,
	PaywallInfo: {
		ArticleLeft: {
			Conversation: number | 'unlimited'; - articles viewed on the conversation.
   			Meter: number |  'unlimited'; - articles viewed on the meter.
			};
		},
		Limit: {
			Conversation: 'unlimited'
			Meter: 'unlimited'
		},
		MinView: "Meter"
	 }
	UserDefinedData: "not-login"
	ZipCodes: ["unknown"]
}
````

@ EventData [example](#action)

Note: this [object](#action) has additional fields:

PaywallInfo (Object, NOT NULLABLE), ArticlesViewed (INT, NULLABLE), ZipCodes (ARRAY, NULLABLE)
*Deleted* - ArticlesLeft
*Added* - PaywallInfo - all information about a paywall views

#### onPaywallShown

*version added: 1.17*

**EventGroup:** onAnyActionEvent,

Fired every paywall appears on the screen

@ EventData

*	Current Action data object

@ EventData [example](#action)

Note: this [object](#action) has additional fields: 

PaywallInfo (Object, NOT NULLABLE), ArticlesViewed (INT, NULLABLE), ZipCodes (ARRAY, NULLABLE)

*Deleted* - ArticlesLeft

*Added* - PaywallInfo - all information about a paywall views

#### onActionClosed

*version added: 1.0*

**EventGroup:** onAnyActionEvent,

Fired every time user closes modal/banner/infobox by clicking Close button (x)
 or dark overlay zone for modals or using esc button

@ EventData

*	Current Action data object

@ EventData [example](#action)

Note: this [object](#action) has additional fields: 

PaywallInfo (Object, NOT NULLABLE), ArticlesViewed (INT, NULLABLE), CloseEvent (STRING, NULLABLE, possible values: closeButton, escButton, clickOutside, closeSpan)

*Deleted* - ArticlesLeft

*Added* - PaywallInfo - all information about a paywall views


#### onButtonClick 

*version added: 1.1*

**EventGroup:** onAnyActionEvent,

Fired every time user clicks on any element that has 'data-mg2-action=click' attribute. By default all buttons and links of ConneXt's templates have this attribute.

To track these events we can add data-connext-userdefined attribute to elements in action settings, and then check property UserDefinedDataAttr in event object.

@ EventData

* ~~ArticlesLeft~~ – articles left to the paywall. Can be number or “unlimited”
* ~~ArticlesViewed~~ – articles viewed in the conversation. Number.
* ButtonHTML – HTML of clicked element. String
* ZipCodes – Array of zip codes. Array.
* UserDefinedDataAttr – custom data defined in UserDefinedDataAttr attribute. String.
* `PaywallInfo`- object

@ EventData example

````javascript
	{
		PaywallInfo: {
			ArticleLeft: {
				Conversation: number | 'unlimited'; - articles viewed in the conversation.
   				Meter: number |  'unlimited'; - articles viewed on the meter.
			};
			Limit: {
				Conversation: number;
   				Meter: number;
			};
			MinView: string;
		},
		ButtonHTML: '',  //button HTML
		ZipCodes: ["00000"], //array of zip codes
		UserDefinedDataAttr: 'Attr data' // data from userdefined-data attribute
	}

````

#### onNewsdayButtonClick

**EventGroup:** onAnyActionEvent,

*version added: 1.12*

Fired every time user clicks on any element that has an attribute `'data-mg2-action=”click-Newsday”'`.

@ EventData – empty


## onAnyAccountStatusEvent

*version added: 1.17*
	
List of triggers:<br>
onNotAuthorized, 
onAuthorized, 
onLoggedIn, 
onHasAccess, 
onHasAccessNotEntitled, 
onHasNoActiveSubscription

#### onNotAuthorized | onAuthorized | onHasAccess

*version added: 1.0*

**EventGroup:** onAnyAccountStatusEvent,

Fired every time when access is checked 

@ EventData

*	AuthSystem	 with information about currently used Authentication system
*	MG2AccountData	with mg2 user account information
*	AuthProfile 	with 3rd party account service user profile data (for different 3rd party account services different objects will return)

@ EventData example
<pre><code>
{
	AuthSystem: 'Auth0',
	MG2AccountData: <a href="#userdata">object</a>,
	AuthProfile: <a href="#userprofile">object</a>
}
</code></pre>

#### onHasAccessNotEntitled | onHasNoActiveSubscription

*version added: 1.8*

**EventGroup:** onAnyAccountStatusEvent,

Fired every time when access is being checked 

@ EventData

*	AuthSystem with information about currently used Authentication system
*	MG2AccountData with mg2 user account information
*	AuthProfile with 3rd party account service user profile data (for different 3rd party account services different objects will return)

@ EventData example

<pre><code>
{
	AuthSystem: 'Auth0',
	MG2AccountData: <a href="#userdata">object</a>,
	AuthProfile: <a href="#userprofile">object</a>
}
</code></pre>

#### onLoggedIn 

*version added: 1.7*

**EventGroup:** onAnyAccountStatusEvent,

Fired every time when access is checked and t user is logged in (no matter whether he has access or not)

@ EventData

*	AuthSystem with information about currently used Authentication system
*	MG2AccountData with mg2 user account information
*	AuthProfile with 3rd party account service user profile data (for different 3rd party account services different objects will return)

@ EventData example

<pre><code>
{
	AuthSystem: 'Auth0',
	MG2AccountData: <a href="#userdata">object</a>,
	AuthProfile: <a href="#userprofile">object</a>
}
</code></pre>

## onAnyIPAccessEvent

*version added: 1.17*
	
List of triggers:<br>
onAccessTemplateShown, onAccessTemplateClosed, onAccessGranted, onAccessDenied

#### onAccessTemplateShown

*version added: 1.9*

**EventGroup:** onAnyIPAccessEvent,

This event fires every time when access template is displayed.

@ EventData

*	Null - No event arguments

#### onAccessTemplateClosed 

*version added: 1.9*

**EventGroup:** onAnyIPAccessEvent,

This event fires every time when user closes an access template.

@ EventData

*	CloseEvent 

@ EventData example

	{
		CloseEvent: 'closeButton',
	}

#### onAccessGranted 

*version added: 1.9*

**EventGroup:** onAnyIPAccessEvent,

This event fires every time when user gets access in Allowed ip list set.

> When codes are not required

@ EventData

(*Added*)
* AccessEndDate
* AccessStartDate
* ClientId

> When codes are required

@ EventData
	null

#### onAccessDenied 

*version added: 1.9*

**EventGroup:** onAnyIPAccessEvent,

This event fires every time user has access denied by an Allowed Ip list set modal.

@ EventData

> When codes are not required

(*Added*)
* AccessEndDate
* AccessStartDate
* ClientId

> When codes are required

@ EventData
	null

## onAnyActivationEvent

*version added: 1.17*
	
List of triggers:<br>
onActivationFormShown, onActivationLoginStepShown, onActivationLoginStepClosed, onActivationLinkStepShown, onActivationLinkStepClosed, onActivationLinkStepSubmitted, onActivationLinkSuccessStepShown, onActivationLinkSuccessStepClosed, onActivationLinkErrorStepShown, onActivationLinkErrorStepClosed, onActivationFormClosed

#### onActivationFormShown

*version added: 1.11*

**EventGroup:** onAnyActivationEvent,

Fired when an  activation form is displayed. 

@ EventData

*	Null - No event arguments

#### onActivationLoginStepShown 

*version added: 1.11*

**EventGroup:** onAnyActivationEvent,

Fired when user sees a Login step on the Activation modal 

@ EventData

*	Null - No event arguments       

#### onActivationLoginStepClosed 

*version added: 1.11*

**EventGroup:** onAnyActivationEvent,

This event fires every time when user closes an activation login step.

@EventData

*	ActivateStatus 
*	CloseEvent

@EventData example

	{
		ActivateStatus: 'success',   //status of activation flow:  success | error | null
		CloseEvent: 'closeButton',	// Values: closeButton | clickOutside | escButton. 
	}                

#### onActivationLinkStepShown 

*version added: 1.11*

**EventGroup:** onAnyActivationEvent,

Fired when user sees Activation step. 

@ EventData

*	Null - No event arguments       

#### onActivationLinkStepClosed 

*version added: 1.11*

**EventGroup:** onAnyActivationEvent,

This event fires every time when user closes an activation template on the ‘Activate’ step.

@EventData

*	ActivateStatus 
*	CloseEvent

@EventData example

	{
		ActivateStatus: 'success',   //status of activation flow:  success | error | null
		CloseEvent: 'closeButton',	// Values: closeButton | clickOutside | escButton. 
	}                

#### onActivationLinkStepSubmitted 

*version added: 1.11*

**EventGroup:** onAnyActivationEvent,

Fired when Activation step was submitted

@EventData

*	ActivateBy,

@EventData example

	{
		ActivateBy: “ActivateByAccountNumber” 
	}                

#### onActivationLinkSuccessStepShown 

*version added: 1.11*

**EventGroup:** onAnyActivationEvent,

Fired when verification of an account was completed successfully.

@EventData

*	ActivateBy,

@EventData example

	{
		ActivateBy: “ActivateByAccountNumber” 
	}                

#### onActivationLinkSuccessStepClosed 

*version added: 1.11*

**EventGroup:** onAnyActivationEvent,

This event fires every time when user closes an activation template on the ‘Success’ step.

@EventData

*	ActivateStatus 
*	CloseEvent

@EventData example

	{
		ActivateStatus: 'success',   //status of activation flow:  success | error | null
		CloseEvent: 'closeButton',	// Values: closeButton | clickOutside | escButton. 
	}                         

#### onActivationLinkErrorStepShown 

*version added: 1.11*

**EventGroup:** onAnyActivationEvent,

Fired when verification of an account was not completed due to the errors.

@EventData

*	ActivateBy,

@EventData example

	{
		ActivateBy: “ActivateByAccountNumber” 
	}                

#### onActivationLinkErrorStepClosed 

*version added: 1.11*

**EventGroup:** onAnyActivationEvent,

This event fires every time when user closes an activation template on the ‘Error’ step.

@EventData

*	ActivateStatus 
*	CloseEvent

@EventData example

	{
		ActivateStatus: 'success',   //status of activation flow:  success | error | null
		CloseEvent: 'closeButton',	// Values: closeButton | clickOutside | escButton. 
	}                         

#### onActivationFormClosed 

*version added: 1.11*

**EventGroup:** onAnyActivationEvent,

This event fires every time when user closes an activation template on any step.

@EventData

*	ActivateStatus 
*	CloseEvent

@EventData example

	{
		ActivateStatus: 'success',   //status of activation flow:  success | error | null
		CloseEvent: 'closeButton',	// Values: closeButton | clickOutside | escButton. 
	}                         

#### onActivationAccountCreated 
*version added: 1.17.7*
**EventGroup**: onAnyActivationEvent

This event fires every time when account was created.

@EventData
*	Email
*	DisplayName

@EventData example
<pre>{
    Email: ‘test@mail.ru’,   
    DisplayName: 'DisplayName', 
}    </pre>                      
  

## onAnyLoginTemplateEvent

*version added: 1.17*
	
List of triggers:<br>
onLoginShown, onLoginClosed, onLoginSuccess, onLoginError

#### onLoginShown 

*version added: 1.14*

**EventGroup:** onAnyLoginTemplateEvent,

Works only for MG2 authentication system and Newzware authentication system. Fired every time user clicks on any element that has an attribute `'data-mg2-action=”login”` and login modal shows.

@ EventData 

	{
		LoginModalName: ‘login-modal-b’,  // name of login modal
	}

#### onLoginClosed 

*version added: 1.14*

**EventGroup:** onAnyLoginTemplateEvent,

Works only for MG2 and Newzware authentication system. Fired every time user closes login template. 

@ EventData 

	{
		CloseEvent: ‘escButton’, // how it closed
	}


#### onLoginSuccess 

*version added: 1.14*

**EventGroup:** onAnyLoginTemplateEvent,

Fired every time user success login. 

@ EventData 

<pre><code>
{
AuthSystem: 'Auth0',
MG2AccountData: <a href="#userdata">object</a>,
AuthProfile: <a href="#userprofile">object</a>
}
</code></pre>

#### onLoginError 

*version added: 1.14*

**EventGroup:** onAnyLoginTemplateEvent,

Fired every time when login is fail. For all auth systems.

@ EventData 

	{
		ErrorMessage: 'message'
	}


## onAnyNewsletterEvent
*version added: 1.17.3*
	
List of triggers:<br>
onNewsletterSignUp, 
onNewsletterSignUpFails, 
onNewsletterArival

#### onNewsletterArrival

*version added: 2.2*

**EventGroup**: onAnyNewsletterEvent

Fired when user will be redirected to news site after clicking on a link from email

@ EventData
*	Source

@ EventData example

<pre>
{
	Source: “newsletter”
}
</pre>


#### onNewsletterSignUp 

*version added: 1.17.3*

**EventGroup:** onAnyNewsletterEvent,

Event is firing when users successfully signed up to newsletter via ConneXt newsletter action.

@ EventData

*	Email
*	EmailPreferences - Array<{
						Id,
						Name,
						Description
					}>

@ EventData example

	{
		Email: “test@mailinator.com”
		EmailPreferences: [{Id: “id”, Name: “Test”, Description}, …]
	}

#### onNewsletterSignUpFails 

*version added: 1.17.3*

**EventGroup:** onAnyNewsletterEvent,

Event is firing when users get error during signing up to newsletter via ConneXt newsletter action. 

@ EventData 

* PostModel - subscribe model ({email, emailPreferences})
* Error


## onAnyRegistrationEvent

*version added: 2.5*
	
List of triggers:<br>
OnRegistrationClosed, 
OnRegistrationError, 
OnRegistrationShown,
OnRegistrationSuccessLogin
OnRegistrationSuccessRegister


#### onRegistrationClosed

*version added: 2.5

**EventGroup:** onAnyRegistrationEvent,

Event is firing when registration template is closed.

@ EventData

	null


#### onRegistrationError

*version added: 2.5

**EventGroup:** onAnyRegistrationEvent,

Event is firing when registration flow is failed.

@ EventData 
	error

#### onRegistrationShown

*version added: 2.5

**EventGroup:** onAnyRegistrationEvent,

Event is firing when registration template is shown.

@ EventData 
	null


#### onRegistrationSuccessLogin

*version added: 2.5

**EventGroup:** onAnyRegistrationEvent,

Event is firing when user register ang login

@ EventData 
	null


#### OnRegistrationSuccessRegister

*version added: 2.5

**EventGroup:** onAnyRegistrationEvent,

Event is firing when user register success

@ EventData 
	null

# Other requirements

## HTML Templates Requirements

In order to ensure consistency, you should follow some important requirements for your HTML/CSS code.

There are 10 types of templates available for Connext:

*	Activation
*	Banner
*	Inline
*	Login
*	Messaging
*	Modal
*	Newsletter
*	Paywall
*	Read More
*	Small Info Box


Every type has a unique behavior and generic html container.

**For Modal use:**

    <div data-display-type="modal" data-width="50" class="Mg2-connext x-editable-text modal fade in">
    <div class="modal-body">
        <div class="connext-actflow-cep-close-wrapper"> <!-- for rounded clode button-->
        <a href="#" class="fa fa-times closebtn" data-dismiss="modal" aria-label="Close"></a>
        </div>
        <div class="contener container-fluid">
        <div class=”custom-tmpl-wrapper”>
            <div class="row" data-nxt-template-step="StepName" data-step-display="block">
            <div class="col-md-12">
                <div class="row" data-nxt-template-substep="SubstepName" data-step-display="block">
                <div class="col-md-12">
                    // your code here
                </div>
                </div>
            </div>
            </div>
        </div>
        </div>
    </div>
    </div>
    

**For Inline use:**

    <div data-display-type="inline" class="Mg2-connext paywall x-editable-text">
    <div class="inline-body">
        <div class="contener container-fluid">
        <div class=”custom-tmpl-wrapper”>
            <a href="#" class="fa fa-times closebtn" data-dismiss="modal" aria-label="Close"></a>
            <div class="row" data-nxt-template-step="StepName" data-step-display="block">
            <div class="col-md-12">
                <div class="row" data-nxt-template-substep="SubstepName" data-step-display="block">
                <div class="col-md-12">
                    // your code here
                </div>
                </div>
            </div>
            </div>
        </div>
        </div>
    </div>
    </div>    

Inline templates can be appended to any html container, according to 'Content Selector' defined at Action setup section of 'Campaigns' page. In order to make Inlines more flexible, use specific classes like 'Mg2-inline-scale-400' that represents parent container width is between 400px and 500px. Connext plugin adds these classes automatically during action execution, so if you want inline template to look well at 300px, prepare appropriate styles for CSS class 'Mg2-inline-scale-300' and so on for any other container width. For example, if parent container width is 480px, the 'Mg2-inline-scale-400' class will be added to inline template container, and so on.
There are 2 modifications for Paywall – ‘Modal Paywall’ and ‘Inline Paywall’. Just use the same templates as for ‘Modal’ or ‘Inline’ and add class ‘.paywall’.


**For Small Info Box use:**

    <div data-display-type="info-box" data-width="20" class="Mg2-connext info-box bottom hide">
    <div class="info-box-body x-editable-text">
        <div class="contener container-fluid">
        <div class=”custom-tmpl-wrapper”>
            <a href="#" class="fa fa-times closebtn" data-dismiss="modal" aria-label="Close"></a>
            <div class="row" data-nxt-template-step="StepName" data-step-display="block">
            <div class="col-md-12">
                <div class="row" data-nxt-template-substep="SubstepName" data-step-display="block">
                <div class="col-md-12">
                    // your code here
                </div>
                </div>
            </div>
            </div>
        </div>
        </div>
    </div>
    </div>
    

**For Banner use:**

	<div data-display-type="mg2bn" class="Mg2-connext mg2bn fullwidth bottom hide">
    <div class="mg2bn-body x-editable-text">
        <div class="contener container-fluid">
        <div class=”custom-tmpl-wrapper”>
            <a href="#" class="fa fa-times closebtn" data-dismiss="modal" aria-label="Close"></a>
            <div class="row" data-nxt-template-step="StepName" data-step-display="block">
            <div class="col-md-12">
                <div class="row" data-nxt-template-substep="SubstepName" data-step-display="block">
                <div class="col-md-12">
                    // your code here
                </div>
                </div>
            </div>
            </div>
        </div>
        </div>
    </div>
    </div>
  

To avoid CSS-conflicts all of your CSS styles should be wrapped with ‘body .Mg2-connext[data-display-type]’ prefix. For example, if all links on the page have CSS style 'a{color: green}', so without any isolation and overridden styles all links at Connext templates will also have green color. Main prefix class 'body Mg2-connext[data-display-type]' helps to prevent it. The best practice is to use any preprocessor to wrap all the styles at once.
To avoid CSS-conflicts, use namespace prefix ‘Mg2-‘ for your general CSS-classes (e.g ‘.Mg2-center’ instead of ‘.center’). 

You can use Bootstrap grid system and its typography – lite custom version of Bootstrap is included.

**For Read More use:**

    <div data-display-type="inline" data-width="20" class="Mg2-connext Mg2-read-more">
    <div class="inline-body x-editable-text">
        <div class="contener container-fluid">
        <div class=”custom-tmpl-wrapper”>
            <div class="row" data-nxt-template-step="StepName" data-step-display="block">
            <div class="col-md-12">
                <div class="row" data-nxt-template-substep="SubstepName" data-step-display="block">
                <div class="col-md-12">
                    // your code here
                </div>
                </div>
            </div>
            </div>
        </div>
        </div>
    </div>
    </div>


**For Messaging use:**

    <div data-display-type="info-box" data-width="400" class="Mg2-connext info-box messaging bottom">
    <span data-tmpl-action-name="Location code" style="display: none;"></span>
    <div class="info-box-body x-editable-text">
        <div class="contener container-fluid">
        <div class=”custom-tmpl-wrapper”>
            <div class="row" data-nxt-template-step="StepName" data-step-display="block">
            <a href="#" class="fa fa-times closebtn" data-dismiss="modal" aria-label="Close""></a>
            <h3 class="messaging-header">Your messages</h3>
            <div class="user-messages-container" data-mg2-container="messages">
                <div class="user-message user-message_default" data-mg2-messaging="default">
                <span class="user-message__message-icon" aria-hidden="true">&#9432;</span>
                <span class="user-message__message-text">Lorem ipsum dolor sit amet.</span>
                </div>
            </div>
            </div>
        </div>
        </div>
    </div>
    </div>



There are also some helpful classes you can use as well:

    .p-0 { padding: 0; }            // Set zero paddings for the element
    .m-0 { margin:0; }              // Set zero margins for the element
    .p-b-2 { padding-bottom:20px; } // Set bottom padding to 20px for the element
    .m-b-1 { margin-bottom:10px; }  // Set bottom margin to 10px for the element
    .m-t-1 { margin-top:10px; }     // Set top margin to 10px for the element
    .m-r-1 { margin-right:10px; }   // Set right margin to 10px for the element
    .m-l-1 { margin-left:10px; }    // Set left margin to 10px for the element

    .m-b-15 { margin-bottom:15px; } // Set bottom margin to 15px for the element
    .m-t-15 { margin-top:15px; }    // Set top margin to 15px for the element
    .m-r-15 { margin-right:15px; }  // Set right margin to 15px for the element
    .m-l-15 { margin-left:15px; }   // Set left margin to 15px for the element

    .m-b-2 { margin-bottom:20px; }  // Set bottom margin to 20px for the element
    .m-t-2 { margin-top:20px; }     // Set top margin to 20px for the element
    .m-r-2 { margin-right:20px; }   // Set right margin to 20px for the element
    .m-l-2 { margin-left:20px; }    // Set left margin to 20px for the element

    .Mg2-text-center { text-align: center; } // Set text alignment to center
    .Mg2-font-italic { font-style: italic; } // Set font style to italic

    .Mg2-align-left{ text-align:left; }   // Set text alignment to left
    .Mg2-align-right{ text-align:right; } // Set text alignment to right


### Predefined template attributes

There are pre-defined attributes you can set for any action template. To use it, just include it to action template on Campaigns page:

*	**{{FreeViewsLeft}}** Use this attribute to show amount of articles left before paywall appear.
*	**{{CurrentViewCount}}** Indicates current article view
*	**{{ExpireTimeLeft}}** Represents time before current conversation expiration
*	**{{UserFullName}}** Use this attribute for output registered user name. User should be logged in.
*	**{{ArticleCost}}** - Use this attribute to show price of article
*	**{{ArticleLeft}}**

### Buttons requirements

Closing button should be a < a> link element. 
It requires ‘closebtn’ class, which describes its appearance. 
Closing button also must contain [data-dismiss="modal"] attribute, which provides default closing behavior. The ‘href’ attribute may be ‘#’ or some real web address. 
In first case button has default behavior and just closes the template. If ‘href’ attribute is an external link, clicking the closing button will redirect user to new page using this link.

There is a list of pre-defined data-attributes, which add appropriate behavior to any button/link. 

Only one [data-mg2-action] attribute per element allowed.


	[data-mg2-action="click"] // will fire 'onButtonClick' Connext event. Clicking on element fire this event without any other specific behavior. All other attributes include 'onButtonClick' firing by default.
	[data-mg2-action="login"] // will fire Connext Login/register modal
	[data-mg2-action="register"] // will fire Connext register modal
	[data-mg2-action="submit"] // will fire initiate subscribing process. In this case, Email input with [data-mg2-input="Email"] attribute is required
	[data-mg2-action="Zipcode"] // will fire start submitting Zipcode. In this case, Zipcode input with [data-mg2-input="Zipcode"] attribute is required
	[data-mg2-action="openNewsletterWidget"] // will fire opening Newsletter Widget if it is available on the page
	[data-mg2-action="activation"] // will fire Activation flow
	[data-mg2-action="logout"] // will fire logout procedure
	[data-mg2-action="connextRun"] // will fire Connext to run 
	[data-mg2-submit="login"] // will initiate login process. Email input with [data-mg2-input="Username"] and Password input with [data-mg2-input="Password"] attribute are required
	[data-mg2-submit="janrainLogin"] // will open Janrain login modal if it's available
	[data-fz-btn="smartAuth"] // will start Flittz flow if it's available
	[data-connext-userdefined] // this attribute can carry any user data and transmit it within Connext events "onButtonClick", "onActionShown"and "onActionClosed"
	[data-connext-template-step], [data-connext-template-substep] // define template steps and substeps. Each template should consist of at least 1 step and 1 substep inside step. Step and substep names should be unique within one template
	[data-step-display=’none / block’] //define default step and substep visibility, first step and first substep should be initially visible

### Generic containers and Template builder requirements


Every template type has its own predefined container and considered as a non-changeable constant. 

Parent container element should have general classes ‘Mg2-connext x-editable-text’. Template created with Template builder consists of 2 parts – predefined container and inner content block. Template builder WYSIWYG area represents inner content block.
 
To create template within WYSIWYG Template builder you need to create Bootstrap layout structure first and then add some content.

If you want any custom template (created outside the WYSIWYG Template builder) to be available for editing in the Template builder, following requirements are mandatory:

*	Template should have Bootstrap layout based on rows and columns with standard Bootstrap classes.

*	Template should have generic wrapper (modal, banner, inline or info-box) as it was described above.


*	Every template should have step-based structure and consist at least one step and one substep inside step. 

Each step is represented by Bootstrap row element (div with class ‘row’) with <pre>[data-nxt-template-step=’StepName’] </pre> attribute and inner wrapper Bootstrap column element (div with class ’col-md-12’). Each step may consist of at least 1 substep which is represented by Bootstrap row element with attribute

<pre>[data-nxt-template-substep=’SubstepName’]</pre>
Steps and substeps should have unique attribute values, to provide correct switching between steps and substeps

<pre>[data-nxt-template-step] 
[data-nxt-template-substep] </pre>

Steps and substeps that are hidden by default should have attributes. First step and first substep should be always visible by default. Although within WYSIWYG Template builder all substeps are initially visible and ready for editing.

<pre>[data-step-display=’none’] </pre>


*	To make any content block editable within Template builder, wrap it with HTML comments 

<!--gm-editable-region--><any content block here><!--/gm-editable-region-->

Used for matched fields

    [data-nxt-input-match] 
Used to show success messages

    [data-nxt-form-success] 
Used to show error messages

    [data-nxt-form-error] 
Used to setup substep width

    [data-sub-step-width] 
Used to define input element on the page

    [data-nxt-input] 
Used to define button element on the page

    [data-nxt-button] 
Used in messaging templates

    [data-mg2-messaging]
    [data-mg2-container] 




# How to

## Not reset viewed articles count

Connext stores information about the count of articles viewed by the user. The plugin calculates count of articles for each conversation separately. Here is a list of actions in the admin site, which resets count of articles for one or all conversations:

1)	Select “reset articles count” checkbox during publish configuration (Configuration section) – that action cannot be undone. 
2)	Change selected campaign name in configuration (Configuration section) – you will lose all views of that campaign. In case if you didn’t select “reset articles count” checkbox during publish that change, views will restore when you return back previous campaign in configuration. 
3)	Remove conversation from campaign (you will lose all views of that conversation)
4)	Make a campaign import with the same name as the campaign in the active configuration, and select the "overwrite" option. In this case, your campaign will be completely deleted, and a new one will be created in its place. This will cause the views to be dropped during the next publication
5)	Change siteCode of current site.
6)	Change configCode of current configuration.
7)	Change environment
8)	Change “cross domain articles count” switcher. 

## Show Connext debug panel

To show Connext debug panel you have to pass on Connext Init options debug attribute as true (see **bold** below)

<pre><code>
        …
        <b>debug: true, // not required, set to true if you want to show debug panel and enable console logging</b>
        …

</code></pre>

			
## Delay Connext start

### Manual start 

To delay Connext start manually you have to pass on Connext Init options silentmode attribute as true 

See **bold** example below

NOTE: this is just a piece of Init function, not a full version

<pre><code>
var mg2Connext = Connext.init({
        …
        <b>silentmode: true, // not required, define it for a special mode, waiting till someone will manually start Connext with 'Connext.run();'</b>
        …
});
</code></pre>

After that at any place in the code you can use following command to start Connext.

    Connext.Run();

### Promise based start

To delay Connext start based on promise you have to define runSettings on Connext Init options 

*	You have to pass promise as a runPromise itself based on which resolution Connext will start
*	We recommend to define also runOffset value in order to start Connnext even if  promise will not be resolved.
*	Whether to define onRunPromiseResolved and onRunPromiseRejected it’s up to every client, those are just appropriate event callbacks. It make sense to define them if you want to subscribe on those events

See **bold** example below

NOTE: this is just a piece of Init function, not a full version

<pre><code>
var mg2Connext = Connext.init({
		…
		<b>runSettings: {	// not required, define it for promise resolve based Connext start
			runPromise: PROMISE_OBJECT,
			runOffset: 0,
			onRunPromiseResolved: function() {
				console.info('Promise resolved')
			},
			onRunPromiseRejected: function() {
				console.info('Promise rejected');
			}
		},
		…
});</b>
</code></pre>

## Integrate with Flittz

To integrate Connext with Flittz you have to pass on Connext Init options integrateFlittz attribute as true. In this case you may skip defining attribute silentmode (it will be ignored and set internally as true).

See **bold** example below

NOTE: this is just a piece of Init function, not a full version
<pre><code>
var mg2Connext = Connext.init({
		…
		<b>integrateFlittz: true, // not required, set to true if you want to integrate with Flittz easily</b>
                 …
});
</code></pre>

Then on a template button/link you should put the following data attribute that will fire Flittz out of a silentmode:

    [data-fz-btn="smartAuth"]

## Integrate with 3rd party Account service

To Integrate ConneXt with 3rd party Account services you have to define two functions inside the authSettings attribute on Connext Init options: CalculateAuthStatusFunc and GetAuthProfileFunc

*	CalculateAuthStatusFunc is used to determine current user status. This function should return JQuery Deferred’s promise with user status argument. Supported user statuses are available in Connext.USER_STATES object.


        USER_STATES: {
                NotLoggedIn: "Logged Out",
                LoggedIn: "Logged In",
                NoActiveSubscription: "No Active Subscription",
                SubscribedNotEntitled: "Subscribed Not Entitled",
                Subscribed: "Subscribed"
        }

*	GetAuthProfileFunc is used to get logged in user’s data. This function should return JQuery Deferred’s promise with user data object argument. This object should have two obligatory properties: MasterId – user’s id and DisplayName.

See Init **bold** example below:

NOTE: this is just a piece of Init function, not a full version

<pre><code>
    <b>var CalculateAuthStatusFunc = function () {
        var deferred = $.Deferred();
        if (/*some condition*/) {
            deferred.resolve(Connext.USER_STATES.LoggedIn);
        }
        return deferred.promise();
    }

    var GetAuthProfileFunc = function () {
        var deferred = $.Deferred();
        deferred.resolve({
            MasterId: id,
            DisplayName: name
        });
        return deferred.promise();
    }</b>


var mg2Connext = Connext.init({
		<b>…
		authSettings: {
			CalculateAuthStatusFunc: CalculateAuthStatusFunc,
            		GetAuthProfileFunc: GetAuthProfileFunc
		},
                 …
});</b>
</pre></code>

## Integrate with Newsletter widget

To integrate Connext with Newsletter widget you can initialize Connext in any available way (there is no specific Init setup for Newsletter integration)

On a template button/link you should put the following data attribute that will fire automatically Newsleter widget if it is available on a page:

    [data-mg2-action="openNewsletterWidget"] // will fire opening Newsletter Widget if it is available on the page

## Setup Activation flow

### Activation in a conversation

To setup Activation flow inside the normal conversations flow you need to define Activation template for each conversation where you want flow to be triggered on user’s demand.

To initialize Connext for this mode you can use any available way (there is no specific Init setup for this mode).

In this mode Activation modal will NOT show until clicking on any link/button with the following data attribute: 

    [data-mg2-action="activation"] // will fire Activation flow

We can set this attribute for any template in the HTML Editor (in action settings).

NOTE: In case if no Activation template is defined for a conversation, nothing will fire even if user will click on the link with “activation” data attribute.


### Activation only configuration

To setup Activation only configuration you need to turn ON this mode on Connext Admin Configurations section. You will need to define as well Activation template and product that will be used for Activation.

#### Normal mode

To initialize Connext for Activation only mode on silentmode you have to pass on Connext Init options silentmode attribute as false (or do not define this attribute since false is default value for it). 

See **bold** example below

<pre><code>
NOTE: this is just a piece of Init function, not a full version
var mg2Connext = Connext.init({
		…
		<b>silentmode: false, // not required, define it for a special mode, waiting till someone will manually start Connext with 'Connext.run();'</b>
                 …
});
</pre></code>

In this mode Activation modal will show immediately after Connext will start. We cannot close modal in this mode.

#### Silent mode
To initialize Connext for Activation only mode on silentmode you have to pass on Connext Init options silentmode attribute as true. 

See **bold** example below

<pre><code>
NOTE: this is just a piece of Init function, not a full version
var mg2Connext = Connext.init({
		…
		<b>silentmode: true, // not required, define it for a special mode, waiting till someone will manually start Connext with 'Connext.run();'</b>
                 …
});
</pre></code>

In this mode Activation modal will NOT show until clicking on any link/button with the following data attribute: 

    [data-mg2-action="connextRun"]

We can set this attribute for any template in the HTML Editor (in action settings).

 
# OBJECTS DETAILS

## Action

### Example:

    ActionType: “Paywall”
    ActionTypeId: 3
    Description: "Change to new modal paywall"
    Name: "Email sub paywall"
    Order: 1
    UserDefinedData: “user def data”


### Child objects:

**ActionType**

*Type:* STRING

*Description:* string value of action type. Can be set up in admin. 


**ActionTypeId**
<br>
*Type:* INT
<br>
*Description:* Id of Action’s type. Can be selected on Campaign page in admin.

List of types:
<br>
1: Banner
<br>
2: Modal
<br>
3: Paywall
<br>
4: Inline
<br>
6: Small info box
<br>
7: JS Call
<br>
11: Newsletter

**Description**
<br>
*Type:* STRING
<br>
*Description:* Description of current action. Can be set up in admin. 

**Name**
<br>
*Type:* STRING
<br>
*Description:* Name of current action. Can be set up in admin.

**Order**
<br>
*Type:* INT
<br>
*Description:* Order of current action in conversation.

**UserDefinedData**

*Type:* STRING

*Description:* user defined data. Can be set up in admin. 

 
## Conversation

### Example: 

    Actions:(6) [{…}, {…}, {…}, {…}, {…}, {…}]
    Name: "fgd"
    Order: 1
    Properties:
        ArticleLeft: 0
        Date:
            Ended: null
            Expiration: null
            Started: “Thu Jun 07 2018 17:30:43 GMT+0300”
        PaywallInfo:
            ArticleLeft: 
                Conversation: “unlimited”,
                Meter: “unlimited”
            Limit:
                Conversation: “unlimited”,
                Meter: “unlimited”
            MinView: ”Meter” 
        PaywallLimit: "1"
        Views: 7,
        ViewType: “Meter”


### Child options: 

**Actions**<br>
*Type:* ARRAY<br>
*Description:* array of [actions](#action)<br>

**Name**<br>
*Type:* STRING<br>
*Description:* Name of conversation 

**Order**<br>
*Type:* INT<br>
*Description:* Order number of conversation in campaign

**Properties**<br>
*Type:* OBJECT<br>
*Description:* This object contains properties of conversation

*Child properties:*

##### ArticleLeft<br>
*Type:* INT/STRING<br>
*Description:* Count of articles user can read before paywall. Usually it is a number (INT), but this value can have string value ‘unlimited’

##### Date<br>
*Type:* OBJECT<br>
*Description:* This object contains information about dates.

Properties of object:	


| Name of property |   Type   | Can be null | Can be not defined |                  Description                   | Possible values  |
|------------------|----------|-------------|--------------------|------------------------------------------------|------------------|
| Ended            | DATETIME | YES         | NO                 | When this conversation was expired last time   | DATETIME or null |
| Expiration       | DATETIME | YES         | NO                 | When this conversation should expire           | DATETIME or null |
| Started          | DATETIME | YES         | NO                 | When this conversation was started             | DATETIME or null |


##### PaywallLimit<br>
*Type:* STRING<br>
*Description:* Number of first article plugin will block. 
 
##### Views<br>
*Type:* INT<br>
*Description:* Count of viewed articles.



 
## Campaign

### Example:

````javascript
Conversations:{
	Free:[{…}]
	Metered:(2) [{…}, {…}]
	Premium:[{…}]
},
Name:"test"
````



### Child objects:

**Conversations:**<br>
*Type:* OBJECT<br>
*Description:* Can contain 3 properties: Free, Metered and Premium. All of them are arrays of [conversations](#conversations).

**Name:**<br>
*Type:* STRING<br>
*Description:* Name of campaign.


## Segment

### Example:

	TypeName:"UserState"

> [!WARNING]
> v 2.5 SegmentType rename to TypeName

### Child objects:

**TypeName**<br>
*Type:* STRING<br>
*Description:* Type of segment. Can be: | AdBlock | ArticleAge | Device Type | Flittz Status | Geo | Hidden Field
| Incognito Mode | JSVar | Meta | Newsletter Reader | Newsletter Session
| Promise | Subdomain | URL Mask | URL Param | User State |



## Rule

### Example: 

	Description:""
	MeterLevelId:2
	Name:"TestDD_DM_Rule"
	Priority:1
	Segments:(10) [{…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}]


### Child objects:

**Description**<br>
*Type:* STRING	<br>
*Description:* Description of rule

**MeterLevelId**<br>
*Type:* INT	<br>
*Description:* Id of meter level 

**Name**<br>
*Type:* STRING<br>	
*Description:* Name of rule

**Priority**<br>
*Type:* INT	<br>
*Description:* Priority of rule

**Segments**<br>
*Type:* ARRAY	<br>
*Description:* Array of [segments](#segment)
 
## DynamicMeter

### Example:

	Active:true
	Description:""
	Name:"TestDD_DM"
	Rules:(2) [{…}, {…}]

### Child objects:

**Active**<br>
*Type:* BOOLEN	<br>
*Description:* is this dynamic meter active

**Description**<br>
*Type:* STRING	<br>
*Description:* Description of dynamic meter

**Name**<br>
*Type:* STRING	<br>
*Description:* Name of dynamic meter

**Rules**<br>
*Type:* ARRAY	<br>
*Description:* Array of [rules](#rule)



 
## Client

### Example:

	Active:true
	Code:"Newsday"
	Name:"Newsday"

### Child objects: 

**Active**<br>
*Type:* BOOLEN	<br>
*Description:* is this client active

**Code**<br>
*Type:* STRING	<br>
*Description:* code of this client

**Name**<br>
*Type:* STRING	<br>
*Description:* Name of this client



 
## Site

### Example:

	Active:true
	Client:{id: 8, Name: "Newsday", Code: "Newsday", …}
	RegistrationTypeId:5
	SiteCode:"NSDY"

### Child objects: 

**Active**<br>
*Type:* BOOLEN	<br>
*Description:* is this site active

**Client**<br>
*Type:* OBJECT	<br>
*Description:* [Client](#client) object

**RegistrationTypeId**<br>
*Type:* INT	<br>
*Description:* Id of site’s registration type

**SiteCode**<br>
*Type:* STRING	<br>
*Description:* Code of current site
 




## Settings

*Type:* OBJECT	<br>
*Can be null:* NO<br>
*Can be not defined:* NO<br>
*Description:* This object contains settings of current configuration

### Example:
    ActivationOnlyConfiguration: false
    Code: "NSDY"
    DefaultMeterLevelId: 2
    DefaultProduct: null
    LastPublishDate: 2019-03-04T11:03:28+03:00 
    Name: "Test"
    ReturnUrl: null
     Site: {Active: true, RegistrationTypeId: 1, SiteCode: "TNS", Client: {…}}
    UseParentDomain: false


### Child objects: 

**Code**<br>
Type: STRING<br>
Description: Code of configuration


**DefaultMeterLevel**<br>
*Type:* INT<br>
*Description:* Id of default meter level

**DefaultProduct**<br>
*Type:* STRING<br>
*Description:* Value of default product

**LastPublishDate**<br>
*Type:* STRING<br>
*Description:* Date of latest publish of current configuration

**Name**<br>
*Type:* STRING<br>
*Description:* Name of current configuration

**ReturnUrl**<br>
*Type:* STRING<br>
*Description:* Default return URL value

**Site**<br>
*Type:* OBJECT<br>
*Description:* [Site](#site) object


**ActivationOnlyConfiguration** <br>
*Type:* BOOLEAN<br>
*Description:* Is it activation only configuration

**UseParentDomain**<br>
*Type:* BOOLEAN<br>
*Description:* Is cross domain logic turned on


 
## AllowedIPlistSets

*Type:* ARRAY<br>
*Can be null:* NO<br>
*Can be not defined:* NO<br>
*Description:* array of allowed IP lists


### Example:

	0:
	Active:true
	CodesAreNotRequired:false
	Name:"IP list 1"
	1:{Name: "dgjdfhjkdfh", Active: true…}

### Details of item of array: 

**Active**<br>
*Type:* BOOLEN	<br>
*Description:* is this allowed IP list active

**CodesAreNotRequired**<br>
*Type:* BOOLEN	<br>
*Description:* is this allowed require codes

**Name**<br>
*Type:* STRING 	<br>
*Description:* Name of allow IP list set


 
## Configuration

### Example:

	AllowedIPlistSets:(2) [{…}, {…}]
	Campaign:{Name: "-> Campaign for Demos", Conversations: {…}}
	DynamicMeter:{Active: true, Description: null, Name: "All premium meter", Rules: Array(1)}
	Settings:{Code: "QWE", DefaultMeterLevelId: 2, DefaultProduct: null, LastPublishDate: Thu Jun 07 2018 19:00:13 GMT+0300 (Russia Standard Time), Name: "TestConfig1", …}
	Site:{Active: true, RegistrationTypeId: 1, SiteCode: "TNS", Client: {…}}

### Child objects:

**Campaign**<br>
*Type:* OBJECT 	<br>
*Description:* [Campaign](#campaign) object

**DynamicMeter**<br>
*Type:* OBJECT 	<br>
*Description:* [DynamicMeter](#dynamicmeter) object

**Settings**<br>
*Type:* OBJECT 	<br>
*Description:* [Settings](#settings) object

**Site**<br>
*Type:* OBJECT<br> 	
*Description:* [Site](#site) object

**AllowedIPlistSets** <br>
*Type:* ARRAY 	<br>
*Description:* AllowedIPlistSets array

 
## UserProfile

*Type:* OBJECT <br>	
*Description:* Profile of user from 3rd party authentication system

### Example:

Auth0:https://auth0.com/docs/user-profile/user-profile-structure

	clientID:"qaM1sDGqd4HYHfXoaRtb7wNHL0Y6lqb8"
	created_at:"2018-04-09T08:49:09.954Z"
	email:"lava@marketingg2.com"
	email_verified:false
	identities:Array(1)
	0:
		connection:"Username-Password-Authentication"
		isSocial:false
		provider:"auth0"
		user_id:"5acb290544c2427e1fd9e199"
	name:"lava@marketingg2.com"
	nickname:"lava"
	picture:"https://s.gravatar.com/avatar/5a3afdfc98545b70af740ef5f1218827?s=480&r=pg&d=https%3A%2F%2Fcdn.auth0.com%2Favatars%2Fla.png"
	sub:"auth0|5acb290544c2427e1fd9e199"
	updated_at:"2018-04-09T08:49:10.346Z"
	user_id:"auth0|5acb290544c2427e1fd9e199"
	user_metadata:
		displayName:"lava"
		mg2:
				has_subscription:false

Janrain: 

	null

MG2: 

	null	

Custom: 

	DisplayName:"TESTTSET123@MAILINATOR.COM"
	MasterId:"bc76c14b05a5f9ef734dc50152e48aa2"

### Details:

This object plugin is returned from 3rd party system and storing in Local Storage. <br>
Structure of auth0 profile: https://auth0.com/docs/user-profile/user-profile-structure

For Janrain and MG2 authentication systems plugin is not storing profile of user. <br>
For Custom authentication system plugin can store any custom data.


 
## UserData

*Type:* OBJECT 	<br>
*Can be null:* YES<br>
*Can be not defined:* NO<br>
*Description:* Profile of user from account services

### Example:
    AuthSystem: "MG2"
    DigitalAccess:
        AccessLevel:
            IsPremium: true
            IsPurchase: false
            IsUpgrade: false
        EEditionUrl: null
        Errors: null
        IsAuthorized: true
        Subscription:
            AccountNumber: "1353748"
            FirstName: "RACHAEL"
            HouseHoldSubscriptionLevel: 10
            LastName: "DUNBAR"
            PaperCode: "MERC"
        Success: true
    IgmRegID: "z3yFrUU%2bgyQ%3d",
	NzwLid: '', //newzware auth system
    MasterId: "200000"
    OwnedSubscriptions:
        0:
            AccountNumber: "1353748"
            FirstName: "RACHAEL"
            HouseHoldSubscriptionLevel: 10
            LastName: "DUNBAR"
            PaperCode: "MERC"
    UserToken: null


### Child objects:

**AuthSystem**<br>
*Type:* STRING 	<br>
*Can be null:* YES<br>
*Can be not defined:* YES<br>
*Description:* Type of authentication system. <br>
*Possible values:* MG2  | Auth0 |  Janrain | Custom

**DigitalAccess**<br>
*Type:* OBJECT | STRING 	<br>
*Can be null:* YES<br>
*Can be not defined:* YES<br>
*Description:* Object contains response from DigitalAccess endpoint of Account services API.  

##### Examples:

	DigitalAccess:
        AccessLevel:
            IsPremium:true
            IsPurchase:false
            IsUpgrade:false
        EEditionUrl:null
        Errors:null
        IsAuthorized:true
        Subscription:
            AccountNumber:"1353748"
            DateStop:Fri Jun 15 2018 13:26:59 GMT+0300 (Russia Standard Time) {}
            FirstName:"RACHAEL"
            HouseHoldSubscriptionLevel:10
            LastName:"DUNBAR"
            PaperCode:"MERC"
        Success:true

**IgmRegID**<br>
*Type:* STRING 	<br>
*Description:* Value of cookie for supporting SSO (for MG2 authentication system)

**MasterId**<br>
*Type:* STRING 	<br>
*Description:* customer registration id

**Subscriptions**<br>
*Type:* ARRAY	<br>
*Description:* array of subscription objects

##### Example of structure: 

	Subscriptions:
	OwnedSubscriptions:Array(1)
	0:
	AccountNumber:"1353748"
	FirstName:"RACHAEL"
	HouseHoldSubscriptionLevel:10
	LastName:"DUNBAR"
	PaperCode:"MERC"

**UserToken**<br>
*Type:* STRING	<br>
*Can be null:* YES<br>
*Can be not defined:* YES<br>
*Description:* Authentication token of user.
