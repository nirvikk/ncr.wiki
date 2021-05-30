* Login to the affected RS server .
* Open CMD and type iisreset /stop in the store server.
* Open Rabbit http://ncdwr10rqp1mq2:15672/#/queues/ on your browser.
* Search the store number.
* The child notification queue will have 1 message.
* Purge Coldstart, Childdaata queues for the store RS
* Purge ColdstartDeltaInsrumentationQueues for the store RS. 
* Purge Child notification queues for the store RS.
* Purge the queue PURGE Don't DELETE.
* On the store server open C:\Retalix\Utils\CS2Reset and run the CSreset command.
* Open the CS Tool GUI .
* Trigger a new Cold start .
* Make sure it finishes.