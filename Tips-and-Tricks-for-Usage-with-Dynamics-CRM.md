### Configuration

When configuring Imposter, the best practice is to set the **Base URL** to match the following tempalte: `/WebResources/prefix_/`, where `prefix_` is the publisher prefix for the solution you are working with. If you have namespaced your Web Resources to match your Web Resource project's folder structure, then Imposter should be able to take care of the rest. The idea is that Imposter tries to match the requested URL by checking to see if it contains the **Base URL** that is specified in your profile. If you provide a full path for the **Base URL**, the caching token (which can vary) will likely get in the way and your profile becomes tied to a specific server and organization, unlike the recommended approach.

### IFrames

Be cautious with your usage of the **Auto Reload** feature. If you have event handlers attached to any other page than the current page (for example if you've attached an on change handler to a form field), that handler's reference isn't automatically disposed in the event the IFrame is refreshed by Imposter. Therefore the next time the handler attempts to fire, you'd receive an error.