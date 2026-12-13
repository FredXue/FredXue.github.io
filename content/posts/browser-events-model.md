---
title: "Browser Events Model"
date: 2016-03-10T13:18:44+00:00
tags: ['frontend', 'javascript']
aliases: ["/2016/03/10/Event/"]
---

<p><blockquote class="blockquote-center">A Brief Introduction to Browser Events Model</blockquote><br><a id="more"></a></p>
<h2 id="Events-type"><a href="#Events-type" class="headerlink" title="Events type"></a>Events type</h2><ul>
<li>Common/W3C events: Mouse, Keyboard, HTML frame, HTML form</li>
<li>Touch events</li>
<li>Pointer Events<br>…</li>
</ul>
<h2 id="Event-Flow"><a href="#Event-Flow" class="headerlink" title="Event Flow"></a>Event Flow</h2><p>Consider the situation when there are 2 elements nested together. Both have event handlers registered on the same event type, say “click”. When the user clicks on the inner element, there are two possible ways to handle it:</p>
<ul>
<li>Trigger the elements from outer to inner (event capturing). This model is implemented in Netscape Navigator.</li>
<li>Trigger the elements from inner to outer (event bubbling). This model is implemented in Internet Explorer and other browsers.[13]</li>
</ul>
<p>W3C takes a middle position in this struggle. Events are first captured until it reaches the target element, and then bubbled up. During the event flow, an event can be responded to at any element in the path (an observer) in either phase by causing an action, and/or by stopping the event (with method event.stopPropagation() for W3C-conforming browsers and command event.cancelBubble = true for Internet Explorer), and/or by cancelling the default action for the event.</p>
<h2 id="Event-Object"><a href="#Event-Object" class="headerlink" title="Event Object"></a>Event Object</h2><p>The Event object provides a lot of information about a particular event, including information about target element, key pressed, mouse button pressed, mouse position, etc. Unfortunately, there are very serious browser incompatibilities in this area.</p>
<h2 id="Event-handling-models"><a href="#Event-handling-models" class="headerlink" title="Event handling models"></a>Event handling models</h2><p>Events and event handling become central to web programming with the addition of the language to browsers, accompanying a switch in the rendering architecture of browsers from fetch and load page rendering to event driven, reflow based, page rendering. Initially, browsers wait, until they receive all of the resources associated with a page, to parse, process, draw, and present the page to the user. The displayed page remains unchanged until the browser requests a new page. With the change to dynamic page rendering, browsers loop continuously between processing, drawing, presenting content, and waiting for some new event trigger. Event triggers include the completion of the loading of a resource on the network e.g., downloads an image that can now be drawn on the screen, the completion of parsing a resource by the browser e.g., processes the HTML content of a page, the interaction of a user with the contents of the page e.g., clicks a button. </p>
<h3 id="Design-Pattern"><a href="#Design-Pattern" class="headerlink" title="Design Pattern"></a>Design Pattern</h3><p>The event system, at its core, is simply a programming design pattern. The pattern starts with an agreement over a kind of event and:</p>
<ul>
<li>the name String used for the event,</li>
<li>the type of the data structure used to represent the key properties of that event, and</li>
<li>the JavaScript object which will ‘emit’ that event.</li>
</ul>
<p>The pattern is implemented by</p>
<ul>
<li>defining a JavaScript function which takes as an argument the data structure which was agreed upon, and</li>
<li>registering the function using the name String with the object which will emit the event.</li>
</ul>
<h3 id="DOM-Level-0"><a href="#DOM-Level-0" class="headerlink" title="DOM Level 0"></a>DOM Level 0</h3><ul>
<li>inline model:<figure class="highlight javascript"><table><tr><td class="gutter"><pre><span class="line">1</span><br></pre></td><td class="code"><pre><span class="line">&lt;a href=<span class="string">"http://www.example.com"</span> onclick=<span class="string">"triggerAlert('Joe'); return false;"</span>&gt;Joe&lt;<span class="regexp">/a&gt;</span></span><br></pre></td></tr></table></figure></li>
<li>traditional model:</li>
</ul>
<figure class="highlight javascript"><table><tr><td class="gutter"><pre><span class="line">1</span><br><span class="line">2</span><br><span class="line">3</span><br><span class="line">4</span><br><span class="line">5</span><br><span class="line">6</span><br><span class="line">7</span><br><span class="line">8</span><br><span class="line">9</span><br><span class="line">10</span><br><span class="line">11</span><br><span class="line">12</span><br></pre></td><td class="code"><pre><span class="line"><span class="keyword">var</span> triggerAlert = <span class="function"><span class="keyword">function</span> (<span class="params"></span>) </span>&#123;</span><br><span class="line">	<span class="built_in">window</span>.alert(<span class="string">"Hey Joe"</span>);</span><br><span class="line">&#125;;</span><br><span class="line"></span><br><span class="line"><span class="comment">// Assign an event handler</span></span><br><span class="line"><span class="built_in">document</span>.onclick = triggerAlert;</span><br><span class="line"></span><br><span class="line"><span class="comment">// Assign another event handler</span></span><br><span class="line"><span class="built_in">window</span>.onload = triggerAlert;</span><br><span class="line"></span><br><span class="line"><span class="comment">// Remove the event handler that was just assigned</span></span><br><span class="line"><span class="built_in">window</span>.onload = <span class="literal">null</span>;</span><br></pre></td></tr></table></figure>
<h3 id="DOM-Level-2"><a href="#DOM-Level-2" class="headerlink" title="DOM Level 2"></a>DOM Level 2</h3><figure class="highlight javascript"><table><tr><td class="gutter"><pre><span class="line">1</span><br><span class="line">2</span><br><span class="line">3</span><br><span class="line">4</span><br><span class="line">5</span><br><span class="line">6</span><br><span class="line">7</span><br><span class="line">8</span><br></pre></td><td class="code"><pre><span class="line"><span class="comment">//Allows the registration of event listeners on the event target.</span></span><br><span class="line">addEventListener(DOMString type, EventListener listener, boolean useCapture)&#123;&#125;;</span><br><span class="line"></span><br><span class="line"><span class="comment">//Allows the removal of event listeners from the event target.</span></span><br><span class="line">removeEventListener(DOMString type, EventListener listener, boolean useCapture)&#123;&#125;;</span><br><span class="line"></span><br><span class="line"><span class="comment">//Allows sending the event to the subscribed event listeners.</span></span><br><span class="line">disPatchEvent(Event evt)&#123;&#125;</span><br></pre></td></tr></table></figure>
<p>Some useful things to know :</p>
<ul>
<li>To prevent an event from bubbling, developers must call the “stopPropagation()” method of the event object.</li>
<li>To prevent the default action of the event to be called, developers must call the “preventDefault” method of the event object.</li>
</ul>
<p><strong><em>The main difference from the traditional model is that multiple event handlers can be registered for the same event.</em></strong>  The useCapture option can also be used to specify that the handler should be called in the capture phase instead of the bubbling phase. This model is supported by Mozilla, Opera, Safari, Chrome and Konqueror.</p>
<blockquote>
<p>IE soecific model omitted in this article. You can see <a href="https://en.wikipedia.org/wiki/DOM_events#DOM_Level_0" target="_blank" rel="external">here</a></p>
</blockquote>
<h2 id="Create-Custom-Event"><a href="#Create-Custom-Event" class="headerlink" title="Create Custom Event"></a>Create Custom Event</h2><ol>
<li><h3 id="Step-1-Create-a-new-Event-object"><a href="#Step-1-Create-a-new-Event-object" class="headerlink" title="Step 1: Create a new Event object"></a>Step 1: Create a new Event object</h3><figure class="highlight javascript"><table><tr><td class="gutter"><pre><span class="line">1</span><br><span class="line">2</span><br><span class="line">3</span><br><span class="line">4</span><br><span class="line">5</span><br><span class="line">6</span><br><span class="line">7</span><br><span class="line">8</span><br><span class="line">9</span><br><span class="line">10</span><br><span class="line">11</span><br></pre></td><td class="code"><pre><span class="line"><span class="keyword">var</span> event = <span class="keyword">new</span> CustomEvent(</span><br><span class="line">	<span class="string">"newMessage"</span>, </span><br><span class="line">	&#123;</span><br><span class="line">		detail: &#123;</span><br><span class="line">			message: <span class="string">"Hello World!"</span>,</span><br><span class="line">			time: <span class="keyword">new</span> <span class="built_in">Date</span>(),</span><br><span class="line">		&#125;,</span><br><span class="line">		bubbles: <span class="literal">true</span>,</span><br><span class="line">		cancelable: <span class="literal">true</span></span><br><span class="line">	&#125;</span><br><span class="line">);</span><br></pre></td></tr></table></figure>
<p> The second parameter is an object with three properties:</p>
<ul>
<li>detail: a child object providing custom information about the event. In this example, we’ve added a message and time.</li>
<li>bubbles: if true, events will bubble to ancestors of the element which fired the event.</li>
<li>cancelable: if true, events can be canceled using the event object’s stopPropagation() method.</li>
</ul>
</li>
<li><h3 id="Step-2-Dispatch-this-event-on-a-specific-element"><a href="#Step-2-Dispatch-this-event-on-a-specific-element" class="headerlink" title="Step 2: Dispatch this event on a specific element"></a>Step 2: Dispatch this event on a specific element</h3> <figure class="highlight javascript"><table><tr><td class="gutter"><pre><span class="line">1</span><br></pre></td><td class="code"><pre><span class="line"><span class="built_in">document</span>.getElementById(<span class="string">"msgbox"</span>).dispatchEvent(event);</span><br></pre></td></tr></table></figure>
</li>
<li><h3 id="Step-3-Any-number-of-handlers-can-subscribe-to-this-event"><a href="#Step-3-Any-number-of-handlers-can-subscribe-to-this-event" class="headerlink" title="Step 3: Any number of handlers can subscribe to this event"></a>Step 3: Any number of handlers can subscribe to this event</h3> <figure class="highlight javascript"><table><tr><td class="gutter"><pre><span class="line">1</span><br></pre></td><td class="code"><pre><span class="line"><span class="built_in">document</span>.addEventListener(<span class="string">"newMessage"</span>, newMessageHandler, <span class="literal">false</span>);</span><br></pre></td></tr></table></figure></li>
</ol>
