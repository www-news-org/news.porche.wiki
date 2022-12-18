# Welcome to the News.Porche Wiki!

Users today want additional control over their online experience. Additionally, publishers are faced with a variety of different demands on how they provide notice and choice to their users - from vendor policies to evolving legal requirements. The open source AMP Project is working to give publishers and tech vendors tools to implement their preferred user controls and to support their varied individual compliance requirements on their AMP pages.

[Mobile!](https://newsporche.vercel.app/wiki/home/)

<!-- -->
<!doctype html>
<html ⚡ lang="en">
<head>


<!-- ## Setup -->
 <!-- Import the consent component in the header. -->
  

<style amp-custom>
    :root {
      --space-2: 1rem;   /* 16px */
      --space-3: 1.5rem; /* 24px */
    }
    .lightbox {
      height: 100vh;
      width: 100vw;
      background: rgba(0, 0, 0, 0.7);
      padding: 5% 0;
    }
    .lightbox-content {
      margin: 0 auto;
      padding: var(--space-2);
      background: #fff;
      border-radius: 5px;
      max-width: 700px;
      width: 95%;
      position: relative;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .message {
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .message > h2,
    .message > * {
      margin: var(--space-2) 0;
      min-width: 200px;
      text-align: center;
    }
    .dismiss-button {
      position: absolute;
      right: var(--space-3);
      top: var(--space-2);
      cursor: pointer;
    }
    #post-consent-ui {
      display: flex;
      justify-content: center;
      align-items: center;
      padding: var(--space-3);
    }
  </style>
  </head>
  <body>

  <!-- ## Basic usage -->
  <!--
  The [`amp-consent`](/content/amp-dev/documentation/components/reference/amp-consent.md) component allows you to specify the required user consent for this page using the required `consentRequired` flag. A CORS endpoint can be specified via the `checkConsentHref` attribute which will be checked via a POST request. The response should look like this:

  ```json
  {
    "consentRequired": boolean (required),
    "consentStateValue": enum (accepted/rejected/unknown) (optional),
    "consentString": string (optional),
    "expireCache": boolean (default false),
  }
  ```

  The response will indicate if the element with the id given in `promptUI` will be displayed.
  `amp-consent` will first check localstorage for an existing consent decision and use it if present. Otherwise it will show the `promptUi`, if configured and `consentRequired` is `true`. If `consentRequired` is set to false, `amp-consent will immediately unblock all elements. 
  -->


  <amp-consent id="myConsent" layout="nodisplay">
        <script type="application/json">{
          "consentInstanceId": "advanced-consent",
          "consentRequired": "remote",
          "checkConsentHref": "/documentation/examples/api/get-consent",
          "promptUI": "consentDialog",
          "postPromptUI": "post-consent-ui"
        }</script>
        <div class="lightbox" id="consentDialog">
          <div class="lightbox-content">
            <div class="dismiss-button" role="button" tabindex="0" on="tap:myConsent.dismiss">X</div>
            <div class="message">
              <h2>Headline App</h2>
              <p>This is an important message requiring you to make a choice.</p>
            </div>
            <div id="choice">
              <button on="tap:choice2.show,choice1.hide">Choice 2</button>
            </div>
            <div id="choice1" hidden class="message">
              <p>This is some more information about this choice. Here's a list of items related to this choice.</p>
              <amp-list height="132" layout="fixed-height" src="https://preview.amp.dev/json/consent-items.json" binding="no">
                <template type="amp-mustache">
                  <li>{{.}}</li>
                </template>
              </amp-list>
              <button on="tap:myConsent.accept">Confirm</button>
            </div>
            <div id="choice2" hidden class="message">
              <p>This is some more information about this choice.</p>
              <button on="tap:myConsent.reject">Confirm</button>
            </div>
          </div>
        </div>
        <div id="post-consent-ui">
          <button on="tap:myConsent.prompt()">Update Consent</button>
        </div>
  </amp-consent>

</body></html>