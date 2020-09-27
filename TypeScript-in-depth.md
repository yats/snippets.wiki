# How javascript works

# Javascript compiler and V8

## Useful resources 
[CallStack, WebApis, Eventloop and taskqueue](https://www.youtube.com/watch?v=8aGhZQkoFbQ)

## V8 

![V8](https://commons.wikimedia.org/w/index.php?title=File:V8_JavaScript_engine_logo_2.svg&lang=fr&uselang=fr)

* C'est le moteur javascript développé pour le navigateur Google Chrome et Chromium. 
* Il est également utilisé par NodeJs
* V8 compile directement le code JavaScript en code machine natif avant de l’exécuter, au lieu d'utiliser des techniques plus traditionnelles telles que l’interprétation du bytecode ou la compilation du programme complet en code machine et l’exécution à partir d’un système de fichiers.

# CallStack, WebApis, Eventloop and taskqueue

## Question to set you off on the subject 

In what order will the logs below show up in the console?

```javascript
console.log('First')

setTimeout(function () {
  console.log('Second')
}, 0)

new Promise(function (res) {
  res('Third')
}).then(console.log)

console.log('Fourth')
```
Solution : 

```
First, Fourth, Third, Second.
```

To fully understand this one you need an understanding of JavaScript’s event loop, specifically, the Call Stack, Task Queue, Web APIs (for setTimeout), and the Job Queue.

# Notes 

* See this link for a comprenhensive overview on the subject 
[Comprehensive overview on the subject](https://www.youtube.com/watch?v=8aGhZQkoFbQ)
* An article about the subject 
[Interesting article](https://medium.com/@Rahulx1/understanding-event-loop-call-stack-event-job-queue-in-javascript-63dcd2c71ecd)
* Use this link to try things out 
[Try the call stack ](http://latentflip.com/loupe/?code=JC5vbignYnV0dG9uJywgJ2NsaWNrJywgZnVuY3Rpb24gb25DbGljaygpIHsKICAgIHNldFRpbWVvdXQoZnVuY3Rpb24gdGltZXIoKSB7CiAgICAgICAgY29uc29sZS5sb2coJ1lvdSBjbGlja2VkIHRoZSBidXR0b24hJyk7ICAgIAogICAgfSwgMjAwMCk7Cn0pOwoKY29uc29sZS5sb2coIkhpISIpOwoKc2V0VGltZW91dChmdW5jdGlvbiB0aW1lb3V0KCkgewogICAgY29uc29sZS5sb2coIkNsaWNrIHRoZSBidXR0b24hIik7Cn0sIDUwMDApOwoKY29uc29sZS5sb2coIldlbGNvbWUgdG8gbG91cGUuIik7!!!PGJ1dHRvbj5DbGljayBtZSE8L2J1dHRvbj4%3D)
* Advanced stuff on the subject 
[Article ](https://jakearchibald.com/2015/tasks-microtasks-queues-and-schedules/)

![https://miro.medium.com/max/875/1*iHhUyO4DliDwa6x_cO5E3A.gif](Eventloop mecanism)

* Javascript is a single threaded language, meaning it can run one thing at a time. So how does it run asynchronous stuff ? 
* The answer is, the javascript and its interpretor (V8 for example for Chrome) are single threaded, but the browser is not 
* The browser consists of the following components 
   * The javascript compiler and its call stack 
   * The web apis 
   * The event loop
   * The Task queue


