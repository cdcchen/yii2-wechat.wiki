# yii2-wechat 组件使用说明

### [[1.x 文档请移步到此 >>>]]


### 第一步：在components中加入组件配置：

```php
'wechat' => [
    'class' => 'cdcchen\yii\wechat\QyClient',
    'cache' => 'cache',
]
```

> 注：cache属性为必需项。


### 第二步：在action代码中调用：

```php
/* @var \cdcchen\yii\wechat\QyClient $wechat */
$wechat = Yii::$app->get('wechat');

// 获取 Access Token
/* @var \cdcchen\yii\wechat\Token $token */
$token = $wechat->getAccessToken($corpId, $secret);
```

$token 的类型为 \cdcchen\yii\wechat\Token：
```php
cdcchen\yii\wechat\Token Object
(
    [cropId] => wx4affdfc26d62c294
    [value] => w2M2f2Tj4_-sGHrAv_kdi1__f61exwPUCnvvoJFQ0MPczYttF-22gZuYhV5GHQou
    [expire] => 7200
    [createdAt] => 1462331430
    [group] => admin
)
```