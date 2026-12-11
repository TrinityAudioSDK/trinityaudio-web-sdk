# Chat Widget Developer Guide

*This document describes how to integrate the Trinity Chat widget into a page, how to configure and control it*

> Updated: Sep 25, 2026
> Document version: 1.1

## Integration

In order to integrate the chat widget into your page, place the chat `script` tag into your HTML page.

The chat tag looks like:

```html
<script src="https://trinitymedia.ai/player/chat-js/<UNIT_ID>/?pageURL=<ARTICLE_URL>"></script>
```

`pageURL` should be the canonical URL of the article the reader is on. The widget answers questions
about that article, so the URL decides which content it reads. If you omit it we fall back to the
page's own location, which is usually correct - pass it explicitly when the page URL differs from
the canonical one, for example on a syndicated or paginated view.

```html
<script src="https://trinitymedia.ai/player/chat-js/<UNIT_ID>/"></script>
```

### BODY

The tag can be placed anywhere in the page. By default the widget floats in the bottom-right
corner and does not affect your layout, so its position in the markup does not matter:

```html
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Trinity Page Example</title>
    <meta name="viewport" content="width=device-width, user-scalable=no, initial-scale=1" />
</head>
<body>
<article>Hello!</article>
<script src="https://trinitymedia.ai/player/chat-js/<UNIT_ID>/?pageURL=<ARTICLE_URL>"></script>
<footer></footer>
</body>
</html>
```

### Rendering inside your own element

To place the widget in the article flow instead of floating, add an element where you want it and
pass its CSS selector as `placeholderSelector`:

```html
<div id="chat-here"></div>
<script src="https://trinitymedia.ai/player/chat-js/<UNIT_ID>/?placeholderSelector=%23chat-here"></script>
```

The selector must be URL-encoded (`#chat-here` becomes `%23chat-here` - see
[Encode parameters](#encode-parameters)). If the selector matches nothing, the widget falls back to
the floating corner placement.

## Tag Parameters

The chat widget accepts query parameters, so you can change its configuration on the fly without
changing those settings in your campaign for all widgets.

| Name                                        | Description                                                                                                            | Rewriting unit settings? | Values                     |
|---------------------------------------------|------------------------------------------------------------------------------------------------------------------------|--------------------------|----------------------------|
| [**pageURL**](#encode-parameters)           | URL of the article the widget answers questions about. Defaults to the page's own location                             | -                        |                            |
| [placeholderSelector](#encode-parameters)   | CSS selector of an element to render the widget inside. Without it the widget floats in the bottom-right corner        | -                        | e.g. `%23chat-here`        |
| articleLocale                               | i18n                                                                                                                   | +                        | en, it, uk, etc            |

## API

The Chat widget provides a simple API for controlling it. It is exposed via the global variable
`window.TRINITY_CHAT`. Each method has a `getSignature()` method that returns its signature.

| Property                     | Type     | Description                                                                                                                                              |
|------------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| api                          | Object   | API methods                                                                                                                                              |
| api.createChat(chatId)     | Function | (Re)create the widget for a certain `chatId`. The `chatId` should exist in the `TRINITY_CHAT.chats` object. `chatId` is optional and defaults to the first widget |
| api.destroyChat(chatId)    | Function | Remove the widget specified by `chatId`, including its iframe. `chatId` is optional and defaults to the first widget                                  |
| chats                        | Object   | Widget configuration, keyed by widget id                                                                                                                 |
| chats[chatId]              | Object   | Configuration of the widget under a certain id                                                                                                           |
| isLoaded                     | Boolean  | Indicates if the Trinity initial script has been loaded                                                                                                  |

Single-page applications that change route without a full page load should call
`api.destroyChat()` before navigating away and `api.createChat()` once the new article is rendered.
The widget does not tear itself down on a client-side route change.

#### Events

The chat widget does not emit page-level events yet. `TRINITY_CHAT.message` exists and is currently
empty.

#### Content Security Policy

If your pages send a Content-Security-Policy header, the widget needs:

| Directive   | Value                                                                  |
|-------------|------------------------------------------------------------------------|
| script-src  | `https://trinitymedia.ai` (the tag) and `https://vd.trinitymedia.ai` (the bundle CDN) |
| frame-src   | `https://trinitymedia.ai` (the chat panel renders in an iframe)         |
| connect-src | `https://depart.trinitymedia.ai` (analytics, sent from your page)       |

These cover what runs on *your* page: the tag, the injector bundle, the panel's iframe, and the
analytics the injector sends. The panel itself is a separate document on the serving domain, so
the requests it makes - including the ones that answer the reader's questions - are same-origin
inside the iframe and are not governed by your `connect-src`.

#### Encode parameters

```js
// https%3A%2F%2Fexample.com%2Farticle
encodeURIComponent('https://example.com/article');

// %23chat-here
encodeURIComponent('#chat-here');
```
