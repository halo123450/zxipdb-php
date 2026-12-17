### Usage/使用方法
```shell script
composer require halo123450/zxipdb
```
Your code/你的业务代码
```php
$result = \Halo123450\Zxipdb\IPTool::query('8.8.8.8');
/*
$result = [
    "start" => "8.8.8.8"
    "end" => "8.8.8.8"
    "addr" => array:2 [
        0 => "美国"
        1 => "加利福尼亚州圣克拉拉县山景市谷歌公司DNS服务器"
    ]
    "disp" => "美国 加利福尼亚州圣克拉拉县山景市谷歌公司DNS服务器"
]
 */
$result = \Halo123450\Zxipdb\IPTool::query('240e:e9:8819:0:3::3f9');
/*
$result = [
    "start" => "240e:e9:8800::"
    "end" => "240e:e9:8fff:ffff::"
    "addr" => array:2 [
        0 => "中国江苏省苏州市"
        1 => "中国电信IDC"
    ]
    "disp" => "中国江苏省苏州市 中国电信IDC"
]
 */
$valid = \Halo123450\Zxipdb\IPv4Tool::isValidAddress('114.114.114.114');
/*
$valid = true;
 */
$valid = \Halo123450\Zxipdb\IPv6Tool::isValidAddress('240e:e9:8819:0:3::3f9');
/*
$valid = true;
 */

### 自定义数据库路径 / Custom database path
默认使用包内 `src/database/` 下的库。可在运行时切换（IPv4/IPv6 独立），传 `null` 恢复默认。切换会重置已缓存的库头信息，无需重启。
```php
use Halo123450\Zxipdb\IPv4Tool;
use Halo123450\Zxipdb\IPv6Tool;

IPv4Tool::setDatabasePath('/data/ipdb/ipv4wry.db');
echo IPv4Tool::getDatabasePath();          // 当前 IPv4 库路径
$result = \Halo123450\Zxipdb\IPTool::query('8.8.8.8'); // 自动用新库

IPv6Tool::setDatabasePath('/data/ipdb/ipv6wry.db');
IPv4Tool::setDatabasePath(null);           // 恢复 IPv4 默认路径
```

