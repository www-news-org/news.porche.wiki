# Welcome to the News.Porche Wiki!



[Mobile!](https://newsporche.vercel.app/wiki/home/)

<!--
  ## Introduction

  Users today want additional control over their online experience. Additionally, publishers are faced with a variety of different demands on how they provide notice and choice to their users - from vendor policies to evolving legal requirements. The open source AMP Project is working to give publishers and tech vendors tools to implement their preferred user controls and to support their varied individual compliance requirements on their AMP pages.

  This page demonstrates how a more advanced blocking consent flow can be built. It will show accept and reject buttons, which on click will reveal more information, like a list of used 3rd parties on user acceptance, or a general data usage notice on user rejection.

  Important: The consent is saved to localstorage - after accepting/rejecting it once you will only get the popup dialog again after deleting the localstorage content for this host, for example via [Chrome Dev Tools](https://developers.google.com/web/tools/chrome-devtools/manage-data/local-storage#local-storage).
--><!-- -->
<!doctype html>
<html ⚡ lang="en">
<head>
<meta charset="utf-8">
  <link rel="canonical" href="https://amp.dev/documentation/examples/user-consent/advanced_user_consent_flow/index.html">
  <meta name="viewport" content="width=device-width">
  
<script async src="https://cdn.ampproject.org/v0.js"></script>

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