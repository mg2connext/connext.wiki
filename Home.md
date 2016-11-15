Welcome to the ConneXt wiki!

#Events#
     *onMeterLevelSet - We calculated meter level, the 'rule' object has the rule that was used to determine meter level. We get the entire rule object so we can fire the "onMeterLevelSet" event with this rule data. This event fires either in case of success or fail after function Connext.MeterCalculation.CalculateMeterLevel call.
     *onCampaignFound - At first we need to get configuration from local settings first and if none exist will attempt to get settings from database. Then we call 'processConfiguration' function and fire 'onCampaignFound' inside it.
     *onConversationDetermined - we fire 'onConversationDetermined' after the 'handleArticleView' function inside 'processConversation' function because this even will update our Demo Debug details 'view' html.
     *onHasAccessToken - we call 'hasValidAccessToken' function to check if we have a valid MG2 Access Token. We set an MG2 Access Token for MG2 and Janrain AuthTypes. If 'accessToken' is found in cookies, so we fire 'onHasAccessToken' event.
     *onCriticalError - we fire this event in case of errors during authorisation (unknown AUTH_TYPE)
     *onHasUserToken - when we call 'getUserData' function, this gets user data regardless of the AUTH_TYPE. This will use the appropriate method to getting UserData depending on AUTH_TYPE, since some AUTH_TYPES require ajax calls we use a deferred object for all responses. If 'userToken' exists, we fire 'onHasUserToken '.
     *onUserTokenSuccess - we fire 'onUserTokenSuccess' inside 'processSuccessfulLogin' function because we need to parse the data.Subscriptions. This event is fired regardless if we have access, just that we got data back from GetSubscriptionsByUserToken.
     *onAuthorized, onNotAuthorized -  we fire these events inside 'checkSubscriptionsForAccess' function. This function checks the array of subscriptions from the data object and checks that at least one of them has access based on the AccessRules from the configuration.
     *onDebugNote - we fire it every time we want to send note for debug panel
     *onActionShown – event fires every time the modal/banner/inline/paywall appear on the screen
     *onActionClosed – event fires every time user close modal/banner by clicking Close button (x) or dark overlay zone for modals

