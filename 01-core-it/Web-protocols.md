# Web Protocols

## Key Concepts

- The internet is the global network of connected computers
- The World Wide Web (WWW), Email, Voice over IP (VoIP), and file transfer are examples of services than run on the internet
- Each have their own protocols so that different computers can communicate

## The Web

The web is based on a basic client/server relationship. The client device (Web browser) connects across the internet to a server which responds to its requests with either the requested data or an error message. Web servers themselves can provide the entire data payload, or communicate with other third-party servers to retrive data and pass it on to the client. The primary mechanism of this communication is the **HTTP** protocol suite.

Hypertext Markup Language **(HTML)** is the language of the web. It was originally designed to display simple text documents, but additional tools (browser plug-ins such as Flash, which are now obsolete) allowed for other media to be incorported such as audio and video (Modern HTML5 has built-in support for audio and video).

There are 3 distinct models for web design:

- Those that rely on **browser capabiliites** (client side)
- Those that rely on **server-side** technologies (meaning that the server builds the page first)
- Those that use both (used by most modern sites)

### URLs, URNs, and URIs

A **URL** (Uniform Resource Locator) is the term in popular use for the address of a website or resource. For example, `https://www.google.com/` is a full URL, whereas `google.com` is only the domain name.

A **URI** (Uniform Resource Identifier/Identifier) is a unique sequence of characters used by web technologies to identify a resource. The resource can be physical or logical (a web page, a person, a place and so on).

A **URN** (Uniform Resource Name) is a URI that identifies a resource by a unique, persistent **name**, regardless of where it's stored. It is used to define namespaces (sets of unique names) that remain available over long periods of time, using persistent identifiers. For example, `urn:isbn:0451450523` names a book by its ISBN.

**The relationship between them**

- URI is the umbrella term. URLs and URNs are two kinds of URI.
- A **URL** is a URI that identifies a resource by its **location** and includes the protocol used to access it and where it is, while a URN identifies a resource by its unique permanent name, regardless of where it's stored

**Breakdown of a URL**

- Example: `https://www.example.com:443/docs/page.html?id=5#top`
- **Scheme (protocol):** `https`, how the resource is accessed
- **Host:** `www.example.com`, the domain name of the server
- **Port:** `443`, optional, identifies the service on the server
- **Path:** `/docs/page.html`, the resource on the server
- **Query:** `?id=5`, extra information passed to the server
- **Fragment:** `#top`, a position within the page

### HTTP (Hypertext Transfer Protocol)

HTTP was designed to transfer web pages, but is also used to move other kinds of data over the internet. It is the most widely used protocol on the internet as every day, billions of HTTP requests and responses pass between HTTP **clients** (typically browsers) and HTTP **servers**.

HTTP is **stateless**, which means that each request is independent and so the server doesn't remember earlier requests. This is why cookies are used to remember things between requests.

When a client connects to a server, it sends a request using one of eight methods. The **target resource** is the thing being requested, such as a page or file.

- **GET:** Requests a copy of the target resource. It is by far the most common method on the web today. It retrieves data and doesn't change anything.

- **HEAD:** Identical to GET, except the server must not send a message body in the response. It still sends the same header fields it would have sent for a GET. Useful for retrieving **meta-information** (information about the resource, such as its size or type) in the response headers without transporting the whole content.

- **POST:** Submits data to be processed (e.g. from an HTML form) to the identified resource. The data is in the **body** of the request. It may create a new resource, update existing ones, or both.

- **PUT:** Uploads a representation of the specified resource to the server, for example when an image is uploaded from the client device.

- **DELETE:** Requests that the **origin server** (the server that holds the resource) remove the association between the target resource and its current functionality. Essentially, a request to delete the resource.

- **TRACE:** Echoes back the received request, so the client can see what is being received at the other end of the request chain, for testing or diagnostics. It is often disabled on servers for security reasons.

- **OPTIONS:** Requests information about the communication options available for the target resource, at the origin server or an intermediary. It lets a client find out the options or requirements of a resource, or the capabilities of a server, without performing any action on the resource.

- **CONNECT:** Converts the request connection into a transparent TCP/IP tunnel, usually so that encrypted communication (HTTPS) can pass through an unencrypted HTTP **proxy** (an intermediary server that forwards requests).

- **PATCH:** Makes partial updates to a resource

**Requests and headers**

When a client sends a request, it may include **request headers**: additional information or instructions for the server to act upon. Examples are **Host** (which website is wanted), **Accept** (which formats the client can handle) and **Cookie**.

**Response codes**

When a HTTP server receives a request, it must issue a response. The response tells the client either that the request was valid and will be processed, or that an error occurred and it cannot be processed. Codes can also redirect the client to a different resource.

Response codes are defined in RFC 9110 (an RFC is a formal internet standards document). They are grouped by their first digit:

- **1xx, informational:** passes information to the client.

- **2xx, success:** the request was received, understood and accepted. The most common is **200 OK**. 

- **3xx, redirection:** the requested resource has moved. The server sends the new location, and the client issues a new request to it e.g. 301 Moved Permanently.

- **4xx, client error:** the server cannot fulfil the request because the request is incorrect in some way. The most common examples are: 404 Not Found, 400 Bad Request, 401 Unauthorised, 403 Forbidden.

- **5xx, server error:** the server cannot fulfil the request because of an internal server error e.g. 500 Internal Server Error, 503 Service Unavailable.

**Example of a GET request and a 200 OK response**

![Example of a GET request in HTTP from the client and the HTTP response code 200 "OK" from the server.](<images/HTTP Communication.png>)

**HTTP cookies** are used to identify the browser on a device to a webiste. If the cookie is cleared, the website sees a new visitor.

They let the website track the user's actions on the site and store useful information, such as the contents of a shopping basket on an online shop.

As mentioned [previously](#http-hypertext-transfer-protocol), HTTP is a **stateless** protocol: there is no way to tell whether two HTTP actions are related or separate. **State** means remembering the context of earlier actions.

In early web implementations this wasn't an issue, because every HTTP request was treated as a separate event

- Modern web implementations, such as e-commerce, need to maintain state across multiple HTTP events as the site needs to identify an individual user to create a proper interaction. For example, when shopping online on Amazon:

You request the product page (event 1).
You click "Add to basket" (event 2).
You click "View basket" (event 3). Amazon knows to add products to your basket, based on the identifying cookie on your PC.

Each of these is a separate request, and because HTTP is stateless, the server treats each one as unrelated to the last. Without a cookie, event 3 wouldn't know that you added something in event 2. With a cookie, your browser sends the same identifying value each time, so the server can link the three events together and show your basket. This example shows how cookies work from the **client-side** perspective.

From a **server-side** perspective, the web server instructs the client to store a small piece of data containing an identifying value: the cookie. On further requests to that server, the client sends the cookie back, and the server acts on it according to the logic programmed on the server.

If a server uses cookies and receives a request that doesn't contain a cookie header, it issues a **Set-Cookie response header** containing the cookie data. The client extracts the data from the Set-Cookie header and stores it, typically under the domain name of the server that issued it. The browser then only sends the cookie back to that domain.

**Example:**

1. The browser requests a page and has no cookie for that site.
2. The server replies with the page and a header such as `Set-Cookie: sessionid=a8f3k29x`.
3. The browser stores the cookie.
4. On every later request to that site, the browser sends the header `Cookie: sessionid=a8f3k29x`.
5. The server uses that value to recognise the browser and load its basket.

Many cookies contain random strings that are meaningless to anyone or anything other than the originator (the server that created them). When the server receives the cookie, it uses the cookie data as a reference to look up the real data in a database, such as the user's basket. Not all cookies work this way as some store the data directly, such as a language or theme preference. Storing only a random ID is safer, because nothing sensitive sits on the user's device.

**Types of Cookies**

- **Session cookies** are deleted when the browser closes.
- **Persistent cookies** have an expiry date and last longer, for example to keep you logged in.
- **First-party cookies** come from the site you're visiting
- **Third-party cookies** come from other domains, such as advertisers, and are used to track users across sites.

**Important note**

- UK GDPR and PECR require consent for non-essential cookies, which is why websites show cookie banners.

### Web Browsers

A web browser is a set of distinct utilities that work together to deliver the ability to 'browse the web', below are the components that generally make up a web browser:

- The **GUI** is where the user interacts with the browser and typically includes the URL bar, back and forward buttons, home, refresh and stop buttons, and bookmarks.

- All browsers can decode and render the HTML that web pages are written in which is done by the **rendering engine**. This displays the requested content on the screen. It parses (reads and analyses) the HTML tags, then uses either its own style rules or those from CSS to build a **render tree** and then a render layout, which displays the content. HTML is parsed into a DOM tree (a structured model of the page), combined with CSS into the render tree, laid out (positions and sizes calculated), and then painted on screen

- The **browser engine** connects the user interface to the rendering engine. It queries and manipulates the rendering engine according to the inputs from the various user interfaces.

- **Networking** handles communication to and from the network stack (typically the TCP/IP stack, the layered networking software in the operating system).

- The **JavaScript engine**, like the rendering engine, is designed to interpret the JavaScript code in a web page. Modern engines (V8, SpiderMonkey) usually compile the code as it runs, which is faster than purely interpreting it.

- The UI backend draws basic **widgets** (small interface elements) such as drop-down lists and windows, as directed by the HTML code.

- A database on the local drive of the computer where the browser is installed stores files such as the browsing cache (saved copies of pages and files to speed up reloads), cookies, search history, bookmarks and saved passwords.

- The components are arranged in layers: the user interface at the top, the browser engine and rendering engine in the middle, networking, the JavaScript engine and the UI backend along the bottom, and data storage running alongside all of them.


**Example:**

1. You type a URL in the GUI.
2. The browser engine passes the request to networking, which fetches the HTML.
3. The rendering engine parses the HTML and applies CSS.
4. The JavaScript engine runs any scripts on the page.
5. The UI backend draws the elements on screen.
6. Data storage saves cookies and cached files for next time the page is requested.

**Rendering engines**

- When a page's HTML is retrieved, the rendering engine handles it and defines how the page appears to the end user.
- Different manufacturers use different rendering engines/agents. Some license their proprietary technology to other manufacturers.

- **Trident:** Produced by Microsoft. It drove all versions of Internet Explorer and Skype but Microsoft Edge now uses Blink.

- **Gecko:** Produced by the Mozilla Corporation. Used by Firefox and many other open-source software utilities.

- **Presto:** Produced by Opera Software for its Opera browser. Also used in the Nintendo DSi and Wii games consoles and some Adobe products. In 2013, Opera moved to the WebKit rendering engine. Presto has been discontinued, and Opera now uses Blink.

- **WebKit:** An open-source rendering engine developed jointly by many organisations, including Apple, KDE, Nokia, Google, RIM, Palm and Samsung. Variants of WebKit drive many different web applications. It is the engine in Apple's Safari browser.

- **Blink:** Until 2013, Google Chrome used WebKit. Google then produced a **fork** (a copy of open-source code that is developed separately from then on) called Blink. Blink is part of Google's Chromium open-source project, and is now the engine inside Chrome. Most browsers today use Blink, Gecko (Firefox) or WebKit (Safari).

### HTML (Hypertext Markup Language)

HTML was originally designed as a purely text-based system. The web now includes images, video, audio, live data streaming and more, all of which must be managed by HTML and additional tools. The latest version of HTML, HTML5, reduced this by adding built-in support for audio and video. Since 2019, HTML has been maintained as a continuously updated "HTML Living Standard" with no version numbers, so "HTML5" is effectively the current HTML.

HTML describes a page using **tags**: labels in angle brackets that mark up the content and tell the browser how to treat it.

![Table displaying common HTML Tags](<images/HTML Tags.png>)

**Delivering HTML pages: static pages**

- The easiest page to create is a **static** HTML page, which the browser can render directly.
- It presents information only in HTML. It may contain **hyperlinks** (clickable links) to other HTML pages, but it gives the user nothing except its content. It isn't interactive, and doesn't change by itself, so it isn't **dynamic**.
- An automated process can update static pages, for example an overnight **batch process** (a job that runs at a set time). This was used in the past, but it only changes the page on a schedule and doesn't improve the user experience much.

Other technologies used alongside HTML allow for user interaction: 

- XML (a markup language for structuring and exchanging data)

- JavaScript (a programming language that runs in the browser and makes pages interactive)

- CSS (controls how a page looks and mainly handles presentation rather than any interaction)

- Flash & Silverlight (plug-in technologies for multimedia and applications. Both are no longer supported by Adobe and Microsoft respectively)

- AJAX (a technique where JavaScript sends requests to the server in the background and updates part of a page without reloading the whole page. Modern sites more often send data as JSON instead of XML, but the technique is the same)

### XML (Extensible Markup Language)

