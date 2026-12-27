AIM:
Create a custom EventEmitter that triggers “greet” or “exit”, simulate DOM-like event handling in Node.js using the events module, and visualize the event loop using setTimeout(), setImmediate(), and process.nextTick().

ALGORITHM:
1. Print a synchronous end message, run the program and observe the callback order.
2. Schedule callbacks using process.nextTick(), setTimeout() and setImmediate().
3. Print a synchronous start message.
4. Register two click listeners and emit the click event to execute both listeners.
5. Create another EventEmitter object to represent a DOM-like button.
6. Emit the greet event with a sample name, and then emit the exit event with a sample code.
7. Register a listener for the exit event. The listener should accept an exit code and display a message.
8. Register a listener for the greet event. The listener should accept a name and display a greeting
9. Create an EventEmitter object for custom events.
10. Import the EventEmitter class from the built-in events module.
11. Start the Node.js application.

RESULT:
The output first shows the greet and exit messages, followed by both click-listener messages. “Synchronous start” and “Synchronous end” are printed before queued callbacks. The nextTick callback is processed before the event loop proceeds to timer/check callbacks. The relative order of setTimeout(0) and setImmediate() from the main module is not guaranteed.