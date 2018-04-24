# Events
All event listeners in Connext are defined as callback functions in Init method. Every event returns an event argument with the event specific data. To subscribe to event using callbacks the specific code should be under appropriate callback function. See example:
<pre>
	var mg2Connext = Connext.init({
		siteCode: 'XX',
		configCode: 'CFG1',
		onActionShown: function(e){
			// listener’s code goes here
		},
		onActionClosed: function(e){
			// listener’s code goes here
		}
	});                        
</pre>                      
Connext fires the same events through HTML document object. A consumer can chose any option to listen Connext events, what is more preferable. To subscribe to the event using document object a specific code should be under appropriate `document.addEventListener ()` function. See the example:
<pre>
        document.addEventListener("Connext_event_name",function(e){
           // listener’s code goes here
        })
</pre>
Each callback function of the events gets event object with parameters:

<pre>
{
	AuthSystem: AUTHSYSTEM, //MG2, Auth0, Janrain, Custom
        AuthProfile: details
        MG2AccountData: details,
        CampaignId: 555,
	CampaignName: "Campaign name",
	Config: details,
	Conversation: details,
	EventData: determinate for each event type,
	MeterLevelId: 2,
	MeterLevel: "Metered"
	Action: details
} 
</pre>

A full list of events fired by Connext is below:

## onInit 
_version added: 1.0_

Fired after Plugin was initialized successfully 

@ EventData
* Null - No event arguments

You can either listen to this event or add some custom code to the event call back on Init function

## onMeterLevelSet 
_version added: 1.0_

This event fires in case of success or fail of the Dynamic Meter Level determination

@ EventData
* method: a unique identifier for an action
* level: type of action shown

@ EventData example:
<pre>
{
	"method": "Dynamic", // Values: default | dynamic
	"level": 2,      	// Values: 1 | 2 | 3; (1 - free, 2 - metered, 3 - premium)
	"rule": object,   // value defined only for ‘dynamic’  method
}
</pre>

## onDynamicMeterFound 
_version added: 1.0_

Fired after the Dynamic meter was found locally or received from the server

@ EventData
* Current dynamic meter name

@ EventData example

<pre>
        EventData: “QA_DynamicMeter”   	// dynamic meter name  
</pre>

## onCampaignFound 
_version added: 1.0_

Fired after the Campaign configuration is found locally or received from the server

@ EventData
* Current Campaign object

@ EventData example

## onConversationDetermined 
_version added: 1.0_

Fired when conversation is found

@ EventData
* Current Conversation data object

@ EventData example

## onCriticalError 
_version added: 1.0_

Fired in case of an authorization error (unknown `AUTH_TYPE`) or error during Campaign processing

## onActionShown 
_version added: 1.0_

Fired every time the modal/banner/inline/paywall appears on the screen. 

@ EventData
* Current Action data object

@ EventData example

**Note:** this object has additional fields: 
`ArticlesLeft` (INT, NULLABLE), `ArticlesViewed` (INT, NULLABLE), `ZipCodes` (ARRAY, NULLABLE)
Also it fired on click on `data-mg2-action=login`. In this case eventData is jquery click event callback argument

## onActionClosed 
_version added: 1.0_

Fired every time user closes modal/banner/infobox by clicking Close button (x) or dark overlay zone for modals or using esc button

@ EventData
* Current Action data object

@ EventData example

**Note:** this object has additional fields: 
`ArticlesLeft` (INT, NULLABLE), `ArticlesViewed` (INT, NULLABLE), `ZipCodes` (ARRAY, NULLABLE), `closeEvent` (STRING, NULLABLE, possible values: closeButton, escButton, clickOutside, closeSpan)

Also it fired on click for mg2 auth system wher login modal collapses. In this case eventData is JQuery event callback argument; closeEvent is not set

## onButtonClick 
_version added: 1.1_

Fired every time user clicks on any element that has `'data-mg2-action=click'` attribute. By default all buttons and links of ConneXt's templates have this attribute.
To track these events we can add `data-connext-userdefined` attribute to elements in action settings, and then check property `UserDefinedDataAttr` in event object.

@ EventData
* ArticlesLeft – articles left to the paywall
* ArticlesViewed – articles viewed in the conversation
* ButtonHTML – HTML of clicked element
* ZipCodes – User’s calculated ZIP
* DOMEvent – DOM event object
* UserDefinedDataAttr – custom data defined in UserDefinedDataAttr attribute

@ EventData example
<pre>
{
    ArticlesLeft: 0,
    ArticlesViewed: 4,
    ButtonHTML: '', //button HTML
    ZipCodes: ["00000"],//array of zip codes
    DOMEvent: object, //DOM event object
    UserDefinedDataAttr: 'Attr data' // data from userdefined-data attribute
}
</pre>

## onNotAuthorized | onAuthorized | onHasAccess
_version added: 1.0_

Fired every time when access is checked 

@ EventData
* AuthSystem with information about currently used Authentication system
* MG2AccountData with mg2 user account information
* AuthProfile with 3rd party account service user profile data (for different 3rd party account services different objects will return)

@ EventData example
<pre>
{
        AuthSystem: 'Auth0',
        MG2AccountData: object,
        AuthProfile: object
}
</pre>

## onHasAccessNotEntitled | onHasNoActiveSubscription 
_version added: 1.8_

Fired every time when access is being checked 

@ EventData
* AuthSystem with information about currently used Authentication system
* MG2AccountData with mg2 user account information
* AuthProfile with 3rd party account service user profile data (for different 3rd party account services different objects will return)

@ EventData example
<pre>
{
    AuthSystem: 'Auth0',
    MG2AccountData: object,
    AuthProfile: object
}
</pre>

## onLoggedIn 
_version added: 1.7_

Fired every time when access is checked and t user is logged in (no matter whether he has access or not)

@ EventData
* AuthSystem with information about currently used Authentication system
* MG2AccountData with mg2 user account information
* AuthProfile with 3rd party account service user profile data (for different 3rd party account services different objects will return)

@ EventData example
<pre>
{
        AuthSystem: 'Auth0',
        MG2AccountData: object,
        AuthProfile: object
}
</pre>

## onAccessTemplateShown 
_version added: 1.9_

This event fires every time when access template is displayed.

@ EventData
* UserIP - Current User IP, 
* WhitelistSets – all available allowed IP list sets, 
* FoundInWhithelistSet - allowed IP set where User’s IP was found

@ EventData example
<pre>
{
        WhitelistSets: [], // all whitelist sets,
        FoundInWhithelistSet: object, //where Ip was found 
        UserIP: USER_IP, // calculated user IP,
}
</pre>

## onAccessTemplateClosed 
_version added: 1.9_

This event fires every time when user closes an access template.

@ EventData
* UserIP - Current User IP, 
* WhitelistSets – all available allowed IPs sets, 
* FoundInWhithelistSet - allowed IP sets where User’s IP was found
* closeEvent- determines the way how AccessTemplate was closed

@ EventData example
<pre>
{
        WhitelistSets: [], // all whitelist sets,
        FoundInWhithelistSet: object, //where IP was found 
        UserIP: USER_IP, // calculated user IP,
        closeEvent: 'closeButton',	// Values: closeButton  | clickOutside | escButton. 
}
</pre>

## onAccessGranted 
_version added: 1.9_

This event fires every time when user gets access in Allowed ip list set.

@ EventData
* Success message and status code

@ EventData example
<pre>
{
        message: ‘Success! Now you have full access’,  // success message,
        status: 200, //status code
}
</pre>

## onAccessDenied 
_version added: 1.9_

This event fires every time user has access denied by an Allowed Ip list set modal.

@ EventData
* Error message and status code

@ EventData example
<pre>
{
        message: ‘Any error message’,  // error message,
        status: 400, //status code
}
</pre>

## onActivationFormShown 
_version added: 1.11_

Fired when an  activation form is displayed. 

@EventData
* ActivationSettings

@EventData example
<pre>
{
        ActivationSettings: {
                ActivationFormHtml: ‘’,         // Activation form html
                ActivationFormName: ‘Activate’, // Activation form name
                IsActivationOnly: true          // Type of configuration
        }
}                
</pre>

## onActivationLoginStepShown 
_version added: 1.11_

Fired when user sees a Login step on the Activation modal 

@EventData
* ActivationSettings

@EventData example
<pre>
{
        ActivationSettings: {
                ActivationFormHtml: ‘’,         // Activation form html
                ActivationFormName: ‘Activate’, // Activation form name
                IsActivationOnly: true          // Type of configuration
        }
}                
</pre>

## onActivationLoginStepClosed 
_version added: 1.11_

This event fires every time when user closes an activation login step.

@EventData
* ActivationSettings
* closeEvent

@EventData example
<pre>
{
        ActivationSettings: {
                ActivationFormHtml: ‘’,         // Activation form html
                ActivationFormName: ‘Activate’, // Activation form name
                IsActivationOnly: true          // Type of configuration
        },
        closeEvent: 'closeButton',	// Values: closeButton | clickOutside | escButton. 
}                
</pre>

## onActivationLinkStepShown 
_version added: 1.11_

Fired when user sees Activation step. 

@EventData
* ActivationSettings

@EventData example
<pre>
{
        ActivationSettings: {
                ActivationFormHtml: ‘’,         // Activation form html
                ActivationFormName: ‘Activate’, // Activation form name
                IsActivationOnly: true          // Type of configuration
        }
}              
</pre>

## onActivationLinkStepClosed 
_version added: 1.11_

This event fires every time when user closes an activation template on the ‘Activate’ step.

@EventData
* ActivationSettings
* closeEvent

@EventData example
<pre>
{
        ActivationSettings: {
                ActivationFormHtml: ‘’,         // Activation form html
                ActivationFormName: ‘Activate’, // Activation form name
                IsActivationOnly: true          // Type of configuration
        },
        closeEvent: 'closeButton',	// Values: closeButton | clickOutside | escButton. 
}              
</pre>

## onActivationLinkStepSubmitted 
_version added: 1.11_

Fired when Activation step was submitted

@EventData
* ActivateBy,
* ActivationSettings
* Payload

@EventData example
<pre>
{
        ActivateBy: ‘ActivateByAccountNumber’
        ActivationSettings: {
                ActivationFormHtml: ‘’,         // Activation form html
                ActivationFormName: ‘Activate’, // Activation form name
                IsActivationOnly: true          // Type of configuration
        },
        Payload: {
                AccountNumber: ‘1111’,
                LastName: ‘Name’,
                SearchOption: ‘ActivateByAccountNumber’,
                customRegId: ‘1234’
        }
}                
</pre>

## onActivationLinkSuccessStepShown 
_version added: 1.11_

Fired when verification of an account was completed successfully.

@EventData
* ActivateBy,
* ActivationSettings,
* Response

@EventData example
<pre>
{
        ActivateBy: ‘ActivateByAccountNumber’
        ActivationSettings: {
                ActivationFormHtml: ‘’,         // Activation form html
                ActivationFormName: ‘Activate’, // Activation form name
                IsActivationOnly: true          // Type of configuration
        },
        Response: {}                        // Ressponse from the server
}        
</pre>

## onActivationLinkSuccessStepClosed
_version added: 1.11_

This event fires every time when user closes an activation template on the ‘Success’ step.

@EventData
* ActivationSettings
* CloseEvent
* ActivateStatus

@EventData example
<pre>
{
        ActivationSettings: {
                ActivationFormHtml: ‘’,         // Activation form html
                ActivationFormName: ‘Activate’, // Activation form name
                IsActivationOnly: true          // Type of configuration
        },
        closeEvent: 'closeButton',	    // Values: closeButton | clickOutside | escButton. 
        ActivateStatus: 'success'
}              
</pre>

## onActivationLinkErrorStepShown 
_version added: 1.11_

Fired when verification of an account was not completed due to the errors.

@EventData
* ActivateBy
* ActivationSettings
* Response

@EventData example
<pre>
{
        ActivateBy: ‘ActivateByAccountNumber’
        ActivationSettings: {
                ActivationFormHtml: ‘’,         // Activation form html
                ActivationFormName: ‘Activate’, // Activation form name
                IsActivationOnly: true          // Type of configuration
        },
        Response: {}                        // Response from the server
}                
</pre>

## onActivationLinkErrorStepClosed 
_version added: 1.11_

This event fires every time when user closes an activation template on the ‘Error’ step.

@EventData
* ActivationSettings
* CloseEvent
* ActivateStatus

@EventData example
<pre>
{
        ActivationSettings: {
                ActivationFormHtml: ‘’,         // Activation form html
                ActivationFormName: ‘Activate’, // Activation form name
                IsActivationOnly: true          // Type of configuration
        },
        closeEvent: 'closeButton',	// Values: closeButton | clickOutside | escButton. 
        ActivateStatus: 'error'    //’undefined’ when fired in ‘backToActivate’ Step
}              
</pre>

## onActivationFormClosed 
_version added: 1.11_

This event fires every time when user closes an activation template on any step.

@EventData
* ActivationSettings
* ActivateStatus
* closeEvent

@EventData example
<pre>
{
        ActivationSettings: {
                ActivationFormHtml: ‘’,         // Activation form html
                ActivationFormName: ‘Activate’, // Activation form name
                IsActivationOnly: true          // Type of configuration
        },
        closeEvent: 'closeButton',	// Values: closeButton | clickOutside | escButton. 
        ActivateStatus : ‘’
}
</pre>            

## onFlittzPaywallShown 
_version added: 1.3_

This event fires every time when Flittz modal appears on the screen

@ EventData
* Current Action data object

@ EventData example

**Note:** this object has additional fields: 
`ArticlesLeft` (INT, NULLABLE), `ArticlesViewed` (INT, NULLABLE), `ZipCodes` (ARRAY, NULLABLE), `conversation`, `hasFlittz` (Boolean, nullable)

## onFlittzPaywallClosed 
_version added: 1.7_

This event fires every time when Flittz modal is closed

@ EventData
*conversation - Current Conversation data object
*viewCount – Article View Count
*hasFlittz- an option whether we are integrated with Flittz
*Current Action DOM

@ EventData example
<pre>
{
        conversation: object, 	// Current conversation
        viewCount: 1,
        hasFlittz: true, // ConneXt option ‘integrateFlittz’
        actionDom: object,	// jquery dom element
}
</pre>

## onFlittzButtonClick 
_version added: 1.1_

This event fires every time when user clicks any Flittz button

@ EventData
* Current Action data object

@ EventData example

**Note:** this object has additional fields: 
`viewCount` (INT, NULLABLE), `conversation`, `hasFlittz` (Boolean, nullable)

## onRun 
_version added: 1.10_

This event fires every time when function `Connext.Run()` is called

@ EventData – empty

## onFinish 
_version added: 1.10_

This event fires when Connext finished work 

@ EventData – empty

## onNewsdayButtonClick 
_version added: 1.12_

Fired every time user clicks on any element that has an attribute `'data-mg2-action=”click-Newsday”'`.

@ EventData – Jquery eventData extended with actionId
	
