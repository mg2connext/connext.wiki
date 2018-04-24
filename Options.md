# Options

In the example below you can see that comma-separated as a JS-object should (Options object) be passed to Connext Init method, it should be comma-separated as a JS-object. Options object has the following properties:

## siteCode 
_Version added: 1.0_

This is your `siteCode` which will be provided by your Project Manager. Site code is required: if it is not included or invalid, Connext will not initialize.

## configCode 
_Version added: 1.0_

This is the configuration code that will be used to get all your settings from the Admin. You can get a list of your configCodes by logging into the Admin and clicking on ‘Configurations’  tab.

## silentmode 
_Version added: 1.0_

Not required. Default: `false`. If Silent Mode is true Connext will not be initialized until you run method `Connext.Run()`

## environment 
_Version added: 1.0_

Not required. Default: `'prod'`. This option sets current environment. If these options aren't set plugin will try to find environment in the Site URL. If it is not found in the Site URL-  `'prod'` will be set by default. Environment determines current DB and admin site. Environments:
* `'dev'` (site- dev-admin.mg2connext.com)
* `'test'` (site- test-admin.mg2connext.com)
* `'demo'` (site- demo-admin.mg2connext.com)
* `'stage'` (site- stage-CLIENT-admin.mg2connext.com)
* `'test20'` (site- test20-admin.mg2connext.com)
* `'prod'` (site- CLIENT-admin.mg2connext.com)

## attr 
_Version added: 1.3_

Not required. This option sets up current attributeSet. If you have one configuration for a number of sites, you can set dynamic variables (attributes) in your templates. This code indicates which value should be used for the attribute on a particular site. If the parameter is not specified, ConneXt will use a default attribute value.

## settingsKey 
_Version added: 1.3_

Not required. This option indicates a specific system settings for a particular site. (In case if you use only one siteCode to set up a number of other sites and these sites use different system settings (ex. different account services), this parameter determines which settings should be used

## authSettings 
_Version added: 1.7_

Not required. This option is required only if you want to use 3rd party Account service to manage Authentication/Authorization on ConneXt 

### For Auth0 authentication system:
We are setting here 2 parameters:

* auth0Lock – Instance of Auth0Lock component. Will provide the ability to trigger from Connext initialized on a page customized lock component.
* domain – (string) Domain of auth0 instance. Example – `‘mg2-connext-dev.auth0.com’`. It can be found in auth0 admin’s page. (https://manage.auth0.com)

**Important!** In order to support Auth0 SSO and Lock component both auth0Lock and domain parameters must be passed.
First, you need to include the following link to your website, referencing to the Auth0 lock component (this is a predefined login modal)

<pre>
<script src="https://cdn.auth0.com/js/lock/10.19/lock.min.js"></script> 
</pre>

The following piece of code you need to add before `Connext.Init()`, Here you define  Lock component on you website. Below is an example of lock component initialization (please note **bold** part).

<pre>
var auth0ClientId = "rjkrzBNwdigE0nJ6toKdjGQZ5t7rbIOH";
var auth0InstanceDomain = "mg2-sandbox-dev.auth0.com";
var lock = new Auth0Lock(auth0ClientId, auth0InstanceDomain, {
	auth: {
        	<b>redirect: false,</b>
       		sso: true
		params: {
                		scope: "openid email"
		},
	},
	autoclose: true
});
</pre>

It is important to understand that Lock component has 2 modes: 
* Redirect mode – highlighted part in the code should be set in following way: 

<pre>
redirect = true; 
redirecturl='http://someurl.html'
</pre>

* Popup mode – highlighted part in the code should be set in following way:

<pre>
redirect = false; 
</pre>

Redirect mode is supposed to be used only for cases where you have 1 standard page to redirect (e.g. profile editing). In case if there is no such a page, you are supposed to use the Popup mode.

### For custom authentication system:

We are sending two functions: 

<b>`CalculateAuthStatusFunc`</b>  - this function should return current status of user (possible statuses – 
“Logged Out | Logged In | Subscribed | No Active Subscription | Subscribed Not Entitled”. You can use `Connext.Common.USER_STATES` global variable to get variants of userStatus.  

**Example:**
<pre>
CalculateAuthStatusFunc  : function () {  return isLoggedIn() ? Connext.Common.USER_STATES.LoggedIn : Connext.Common.USER_STATES.NotLoggedIn; }
</pre>

<b>`GetAuthProfileFunc`</b>  - this function should return profile of user if it exists. 

**Example:** 

<pre>
GetAuthProfileFunc  : function () {  return GLOBAl.User.Profile; }
</pre>

## runSettings 
_Version added: 1.10_

Not required. This option exposes specific settings to run the plugin. 

We are setting 4 parameters here:

* `runPromise` –  third-party Promise object, based on which Resolve/Reject Connext should start.
It is supposed to be used if we want Connext to start after any initial process finished;
* `onRunPromiseResolved` –  callback, which is called when runPromise is Resolved (by default internally Connext.Run() is executed).
* `onRunPromiseRejected` – callback, which is called when runPromise is Rejected;
* `runOffset` - time offset in milliseconds after which Connext will run in any case (in case if Promise for some reason did not finish its work);

**NOTE:** default runOffset is equal to 5000 ms.

**NOTE:** In case if Connext was already initialized based on runPromise Resolved (before runOffset happened), and then we try to initialize it after runOffset, Connext will NOT be initialized twice.

**NOTE:** in case if we have runOffset we will call to function Connext.Run even if we don't have runPromise.


## integrateFlittz
_Version added: 1.10_

Not required. This option allows to integrate with Flittz. 

## debug
_Version added: 1.0_

This enables or disables debugging in the console. This should only be turned on if there are any issues, since logging in the console can decrease performance. 

**NOTE:** This is only for the debug messages, all errors and exceptions are displayed in the console regardless of this setting.

## A list of callbacks

A list of Connext event callbacks 

**NOTE:** This is not a separate Options object property, this is just a list of Connext event callbacks that can be present in Options object. See more details in Events section.
