#  Imperative programming(old)
* ## NotificationCenter 
To execute a piece of code any time an event of interest happens, such as the user changing the orientation of the device or the software keyboard showing or hiding on the screen.

* ## The delegate pattern
Lets you define an object that acts on behalf, or in coordination with, another object.

* ## Grand Central Dispatch
To help you abstract the execution of pieces of work. You can schedule blocks of code to be executed sequentially, concurrently, or after a given delay.

* ## Closures
To create detached pieces of code that you can pass around in your code, and finally

-----

# Reactive Programming
The three building blocks of Rx code are observables, operators and schedulers.

## 1. Observables  
Observable<Element> provides the foundation of Rx code: the ability to asynchronously produce a sequence of events that can “carry” an immutable snapshot of generic data of type Element.  
In the simplest words, it allows consumers to subscribe for events, or values, emitted by another object over time.  

The Observable class allows one or more observers to react to any events in real time and update the app’s UI, or otherwise process and utilize new and incoming data.

## 2. Operators 

## 3. Schedulers

* ## Combine
Apple’s own framework for writing reactive asynchronous code with Swift, introduced in and available from iOS 13.

* ## [RxSwift](https://github.com/YamamotoDesu/Yamamoto-Notes/wiki/RxSwift-Topics)
RxSwift is a library for composing asynchronous and event-based code by using observable sequences and functional style operators, allowing for parameterized execution via schedulers.
