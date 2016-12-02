Installation
============

Step 1: Download the Bundle
---------------------------

Execute the following command to download the latest stable version of this bundle:

```bash
$ composer require redjanym/fcm-bundle
```

This command requires you to have Composer installed globally, as explained in the [installation chapter](https://getcomposer.org/doc/00-intro.md) of the Composer documentation.

Step 2: Enable the Bundle
-------------------------

Then, enable the bundle by adding it to the list of registered bundles in the `app/AppKernel.php` file of your project:

```php
<?php
// app/AppKernel.php

// ...
class AppKernel extends Kernel
{
    public function registerBundles()
    {
        $bundles = array(
            // ...

            new RedjanYm\FCMBundle\RedjanYmFCMBundle(),
        );

        // ...
    }

    // ...
}
```

Step 3: Configuration
---------------------

On your `app/config.yml` file add this configuration and insert your Firebase API Key that you can generate in the Firebase Console.

```yaml
redjan_ym_fcm:
    firebase_api_key: "sdadasdasdasdasd245sadas5d4a8sd2d5as4d8s"
```

----

Go to [Send Device Notifications](https://github.com/redjanym/FCMBundle/wiki/Send-Device-Notifications)