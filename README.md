# 搬瓦工WordPress建站教程：从购买VPS到网站上线全流程，选哪个套餐？怎么装环境？如何配置域名和SSL？（附最新套餐价格对比）

搬瓦工WordPress建站，说难也不难，说简单也有几道坎——不是装不上WordPress，是在这之前的环节就把人卡死了。

买了VPS不知道选哪个机房，SSH连上去一脸懵，LNMP装了一半报错，最后关掉窗口算了。这种情况实在太常见了。

所以这篇教程从头捋一遍：从搬瓦工VPS的套餐选择，到环境搭建、WordPress安装，到域名绑定和HTTPS证书配置，尽量把每个卡点说清楚。

**搬瓦工WordPress建站，本质上就是在一台Linux服务器上跑WordPress程序。** 你需要的是：一台海外VPS、一个域名、一套Web服务器环境（Nginx/Apache + MySQL + PHP），然后把WordPress丢进去。搬瓦工提供的就是那台服务器。

---

## 一、搬瓦工建站选哪个套餐？

很多人卡在这一步。打开搬瓦工的套餐列表，Basic、E-Commerce、Ultra……不同系列、不同配置，价格从49.99刀/年到几万刀/年，跨度大得离谱。

建站选套餐，有一个核心原则：**你的目标用户在哪里，就选对应线路的机房**。

WordPress建站，配置要求不高，1GB内存够用，重点是网络线路。如果你的读者主要在中国大陆，晚高峰那段时间的网络质量直接决定用户体验。

### 搬瓦工主要套餐系列对比

| 系列 | 线路特点 | 入门价格 | 建站推荐指数 | 适合场景 |
|------|---------|---------|------------|---------|
| **Basic KVM** | 普通国际线路，部分机房直连中国 | $49.99/年 | ⭐⭐⭐ | 个人博客、学习测试 |
| **E-Commerce (CN2 GIA-E)** | CN2 GIA三网优化，洛杉矶DC6/DC9 | $169.99/年 | ⭐⭐⭐⭐⭐ | 面向国内的正式网站 |
| **E-Commerce SLA** | 99.99%在线率承诺，CN2+CMIN2+CUP | $239.99/年 | ⭐⭐⭐⭐⭐ | 电商/企业级应用 |
| **Ultra (HK/JP CN2 GIA)** | 香港/日本CN2 GIA，延迟极低 | $899.99/年 | ⭐⭐⭐⭐ | 高流量、对延迟敏感 |

**面向国内用户建站，首选 E-Commerce CN2 GIA-E 套餐**，季付 $49.99，年付 $169.99，性价比在所有选项里最高。洛杉矶DC6、DC9机房走三网CN2 GIA线路，国内访问延迟稳定在150ms以内，晚高峰表现也不错。

如果预算紧张、只是学习或做一个小博客，Basic系列的 $49.99/年 入门套餐完全够用。

👉 [立即选购搬瓦工 CN2 GIA-E 套餐，性价比最高](https://bwh81.net/aff.php?aff=74585)

---

## 二、搬瓦工完整套餐价格表

以下是搬瓦工各系列主要在售套餐，数据来源于官网及中文站整理（以实际官网为准）。

### Basic VPS 系列

| 套餐 | 内存 | 硬盘 | 月流量 | 带宽 | 年付价格 | 购买 |
|------|------|------|--------|------|---------|------|
| 20G KVM | 1GB | 20GB SSD | 1TB | 1Gbps | $49.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |
| 40G KVM | 2GB | 40GB SSD | 2TB | 1Gbps | $99.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |
| 80G KVM | 4GB | 80GB SSD | 3TB | 1Gbps | $199.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |
| 160G KVM | 8GB | 160GB SSD | 4TB | 1Gbps | $399.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |

### E-Commerce VPS 系列（CN2 GIA-E）

| 套餐 | 内存 | 硬盘 | 月流量 | 带宽 | 年付价格 | 购买 |
|------|------|------|--------|------|---------|------|
| 1GB方案 | 1GB | 20GB SSD | 1TB | 2.5Gbps | $169.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |
| 2GB方案 | 2GB | 40GB SSD | 2TB | 2.5Gbps | $299.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |
| 4GB方案 | 4GB | 80GB SSD | 3TB | 2.5Gbps | $549.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |

### E-Commerce SLA VPS 系列（99.99% 在线率）

| 套餐 | 内存 | 硬盘 | 月流量 | 带宽 | 年付价格 | 购买 |
|------|------|------|--------|------|---------|------|
| 1GB SLA | 1GB | 20GB RAID-10 SSD | 1TB | 2.5Gbps | $239.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |
| 2GB SLA | 2GB | 40GB RAID-10 SSD | 2TB | 2.5Gbps | $399.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |
| 4GB SLA | 4GB | 80GB RAID-10 SSD | 3TB | 2.5Gbps | $699.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |

### Ultra VPS 系列（香港 / 日本 CN2 GIA）

| 套餐 | 机房 | 内存 | 月流量 | 带宽 | 年付价格 | 购买 |
|------|------|------|--------|------|---------|------|
| 2GB HK | 香港 | 2GB | 500GB | 1Gbps | $899.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |
| 4GB HK | 香港 | 4GB | 1TB | 1Gbps | $1,559.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |
| 2GB Osaka | 日本大阪 | 2GB | 500GB | 1.5Gbps | $499.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |
| 2GB Tokyo | 日本东京 | 2GB | 500GB | 1.2Gbps | $899.99 | [选择此方案](https://bwh81.net/aff.php?aff=74585) |

> 搬瓦工支持支付宝、PayPal、信用卡、银联付款，国内用户购买很方便。购买时记得输入优惠码，可享受约6.77%的循环折扣。

---

## 三、搬瓦工WordPress建站教程：完整步骤

买好VPS之后，打开KiwiVM控制面板记下IP地址、SSH端口号、root密码。这三样东西，后面全程都要用到。

### 第一步：SSH连接到VPS

**Windows用户** 下载 Xshell 或直接用 PowerShell：


ssh root@你的VPS_IP -p SSH端口号


**Mac用户** 打开终端直接跑：


ssh root@你的VPS_IP -p SSH端口号


提示输入密码，粘贴进去（终端不显示，正常）。看到命令提示符就说明连上了。

连不上？先检查SSH端口号对不对——搬瓦工默认端口不是22，要在KiwiVM控制面板里看。

### 第二步：安装宝塔面板（推荐新手）

宝塔面板是目前最省事的选择，图形化界面，装Nginx/Apache、MySQL、PHP全靠点点点，不用手动敲命令。

Debian/Ubuntu系统安装命令：

bash
wget -O install.sh https://download.bt.cn/install/install-ubuntu_6.0.sh && bash install.sh ed8484bec


CentOS系统：

bash
yum install -y wget && wget -O install.sh https://download.bt.cn/install/install_6.0.sh && sh install.sh ed8484bec


安装过程大概需要3-5分钟。装完之后会显示面板地址、用户名和初始密码，复制下来。

> **如果不想用宝塔**，也可以用 LNMP 一键包（Nginx+MySQL+PHP），命令行操作，资源占用更低。命令：`wget http://soft.vpser.net/lnmp/lnmp2.0.tar.gz && tar zxf lnmp2.0.tar.gz && cd lnmp2.0 && ./install.sh lnmp`，安装过程中按提示选择版本即可。

### 第三步：在宝塔面板里安装运行环境

浏览器打开宝塔面板地址，登录进去。

第一次登录会提示安装套件，选 **LNMP（Linux + Nginx + MySQL + PHP）** 方案，推荐组合：Nginx 1.22+ / MySQL 5.7 / PHP 8.1。

点安装，等十分钟左右，喝杯水。

### 第四步：添加网站，配置域名

在宝塔左侧点「网站」→「添加站点」：

- **域名**：填你的域名，比如 `www.example.com`
- **根目录**：默认即可（比如 `/www/wwwroot/www.example.com`）
- **数据库**：勾选创建数据库，设置用户名和密码，**记下来**，后面WordPress配置要用
- **PHP版本**：选 8.1

点提交，站点就创建好了。

创建完去你的域名服务商那里，把域名的A记录解析到这台VPS的IP地址。DNS生效一般需要几分钟到几小时不等。

### 第五步：下载并部署WordPress

SSH连接到VPS，进入网站根目录：

bash
cd /www/wwwroot/www.example.com


下载WordPress（官方最新版）：

bash
wget https://wordpress.org/latest.tar.gz
tar -zxvf latest.tar.gz
mv wordpress/* ./
rm -rf wordpress latest.tar.gz


给目录赋权：

bash
chown -R www:www /www/wwwroot/www.example.com


### 第六步：配置WordPress连接数据库

把 `wp-config-sample.php` 复制一份：

bash
cp wp-config-sample.php wp-config.php
nano wp-config.php


找到以下三行，填入第四步创建的数据库信息：

php
define( 'DB_NAME', '你的数据库名' );
define( 'DB_USER', '你的数据库用户名' );
define( 'DB_PASSWORD', '你的数据库密码' );


保存退出（Ctrl+X → Y → Enter）。

### 第七步：浏览器完成WordPress安装

在浏览器里打开你的域名，会自动跳到WordPress安装界面。

填写：站点名称、管理员用户名、密码、邮箱，点「安装WordPress」。

30秒之内搞定，跳转到登录页面。登录进去，你的WordPress网站就建好了。

👉 [还没购买搬瓦工VPS？点这里查看最新套餐价格](https://bwh81.net/aff.php?aff=74585)

### 第八步：配置HTTPS免费SSL证书

网站上了HTTPS才算正式。宝塔面板里免费申请Let's Encrypt证书，只需几步。

在宝塔「网站」列表里，点你的站点名称旁边的「设置」。进去之后找「SSL」选项卡，选「Let's Encrypt」，勾选你的域名，点申请。

成功之后打开「强制HTTPS」开关。

完成。你的网站现在可以通过 `https://` 访问了。

---

## 四、搬瓦工建站，建议选哪个机房？

买套餐的时候会让你选机房，这个确实有讲究。

**建站首选：洛杉矶 DC6（USCA_6）或 DC9（USCA_9）**。这两个机房走CN2 GIA线路，国内三网（电信/联通/移动）的访问质量都不错，价格也合理。DC9还额外接入了CMIN2（移动高端）和联通CUP线路，对移动用户更友好。

香港机房延迟最低（通常在40ms以内），但价格贵很多。日本大阪软银线路对移动用户特别好，延迟也稳定。

如果你的网站读者主要在中国大陆，**洛杉矶 DC9 是综合性价比最高的选择**，年付 $169.99 起，三网CN2 GIA直达，晚高峰表现稳定。

---

## 五、搬瓦工建WordPress有什么需要注意的？

几个容易踩的坑，提前说清楚。

**内存问题**：WordPress本身不重，但加上插件、缓存、数据库，实际内存消耗会超过预期。建站用1GB内存够用，但如果同时跑多个站或者装了很多插件，2GB更稳。

**缓存插件必装**：没有缓存的WordPress，TTFB（第一字节时间）很容易上800ms。根据搬瓦工中文网站的测试记录，开了缓存插件之后TTFB可以压到200-400ms，体感差异非常明显。推荐 LiteSpeed Cache（免费）或 WP Rocket（付费，$59/年）。

**定期备份**：WordPress的数据在数据库和文件系统里都有，要两个都备份。宝塔面板有定时备份功能，或者用 UpdraftPlus 插件自动备份到Google Drive。

**IP被封风险**：正常建站使用基本不会遇到这个问题。多位长期用户（包括使用搬瓦工超过7年、持有15台VPS的用户）反馈，正规建站从未遇到IP被封的情况。

---

## 六、搬瓦工口碑怎么样？值得买吗？

搬瓦工（BandwagonHost）是加拿大IT7 Networks旗下的VPS品牌，成立于2012年，专注中高端线路多年。

官网标注了 **99.9% 在线率保证**和 **30天退款政策**，这对于买VPS来说是很实在的承诺。实际用下来，机器稳定性确实不错，宕机情况很少见。

KiwiVM控制面板是搬瓦工自主研发的，功能包括系统重装、机房迁移、快照备份、流量统计、API调用等，对建站用户来说基本够用。

👉 [领取搬瓦工最新优惠，查看全套方案](https://bwh81.net/aff.php?aff=74585)

---

## 常见问题（FAQ）

**Q：搬瓦工WordPress建站需要备案吗？**

A：不需要。搬瓦工的服务器都在境外（美国、香港、日本等），境外服务器建站不需要ICP备案。这也是很多个人站长选择搬瓦工的原因之一。

**Q：建WordPress用哪个套餐最合适？**

A：个人博客或小型站，Basic 20G KVM（$49.99/年，1GB内存）就够用了。如果想有更好的国内访问速度，选 E-Commerce CN2 GIA-E 的1GB方案（$169.99/年）。预算再高一点，2GB内存的方案能让你用得更安心，插件装多了也不卡。

**Q：搬瓦工可以用支付宝付款吗？**

A：可以。搬瓦工支持支付宝、银联、PayPal、信用卡多种方式付款，国内用户购买没有障碍。

**Q：WordPress装完之后中文主题怎么找？**

A：在WordPress后台「外观 → 主题 → 安装主题」里搜索，有大量免费中文主题。也可以在 WordPress 官方主题库（wordpress.org/themes）下载后手动上传安装。Astra、Blocksy、GeneratePress 这几个是目前比较流行的轻量主题，配合 Elementor 页面构建器可以做出不错的效果。

**Q：搬瓦工不同机房之间可以免费迁移吗？**

A：部分套餐支持。E-Commerce系列支持在多达12个机房之间随时切换，不额外收费，数据也不会丢失。这点对建站用户来说很实用——如果发现当前机房速度不理想，可以直接切换试试其他机房。

**Q：搬瓦工VPS上只能装一个WordPress网站吗？**

A：不是。宝塔面板支持同一台VPS上托管多个网站，每个网站独立的域名、数据库、文件目录。只要内存和CPU够用，跑3-5个小型网站完全没问题。

---

搬瓦工WordPress建站，入门门槛说高不高，按步骤来基本都能成功。真正花时间的是后续内容创作、SEO优化和速度调优，但那是另一回事了。

先把网站跑起来再说。

👉 [前往搬瓦工选购VPS，开始你的建站之旅](https://bwh81.net/aff.php?aff=74585)
