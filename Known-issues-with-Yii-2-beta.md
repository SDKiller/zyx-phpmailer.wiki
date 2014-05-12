> Unknown method: zyx\phpmailer\Message::getSwiftMessage() 

Using Yii 2 app **beta** in **debug** mode? 

See this issues: https://github.com/yiisoft/yii2/issues/2870 , https://github.com/yiisoft/yii2/issues/3278

Have been fixed already in https://github.com/yiisoft/yii2-debug/ `dev-master`: refer to https://github.com/yiisoft/yii2-debug/commit/1d0d2a02d9651978285013a9449cb54fc5842fa1

To fix this try to replace file ```vendor / yiisoft / yii2-debug / panels / MailPanel.php ``` with the last version from https://github.com/yiisoft/yii2-debug/ ```dev-master``` (or apply diff patch).