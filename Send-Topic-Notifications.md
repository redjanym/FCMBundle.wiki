1. Get the FCM client from the container.

     ```php
       $fcmClient = $this->getContainer()->get('redjan_ym_fcm.client');
     ```

2. Subscribe devices to a Topic
    ```php
       $fcmClient->subscribeDevicesToTopic("TOPIC_ID", array('DEVICE_TOKEN_1', "DEVICE_TOKEN_2", ...));
    ```


3. Create a Topic Notification. 

     ```php
         $notification = $fcmClient->createTopicNotification(
             'Title of Notification', 
             'Body of Notification', 
             'TopicId'
        );
    ```
    In case you need to send extra data or set other notification properties the Notification Entity supports a set of setters and getters like:
    ```php
        $notification->setData($array); and $notification->getData();
        $notification->setPriority('high'); // Excepts 2 priorities, high(default) and low
        $notification->setIcon('name of icon located in the native mobile app');
    ```
    You could also modify the arguments passed in the `createTopicNotification` method.
    ```php
        $notification->setTitle('string');
        $notification->setBody('text');
        $notification->setTopic('string');
    ```
    **The only required field is the Topic Id**

4. Send notification

    ```php
        $fcmClient->sendNotification($notification);
    ```

5. Remove certain devices from Topic

    ```php
       $fcmClient->removeDevicesFromTopic("TOPIC_ID", array('DEVICE_TOKEN_1', "DEVICE_TOKEN_2", ...));
    ```
