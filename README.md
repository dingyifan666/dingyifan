<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>点击充值付款</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            min-height: 100vh;
            /* 背景图全部展示且不变形，适配手机屏幕 */
            background: url("https://i.imgs.ovh/2026/01/21/yALcJg.jpeg") no-repeat center center;
            background-size: contain; /* 保证图片完整显示，不裁剪 */
            background-color: #f5f5f5; /* 背景图未覆盖区域填充默认色 */
            cursor: pointer; /* 提示可点击 */
            touch-action: manipulation; /* 防止手机端双击缩放 */
        }
    </style>
</head>
<body onclick="randomJumpPay()">
    <script>
        // 所有收款通道（金额+链接对应）
        const payChannels = [
            { amount: 100, url: "https://qr.alipay.com/2m611738tr2d610vtpoda85" },
            { amount: 99.99, url: "https://qr.alipay.com/2m615524vdijcsmbesx6o1c" },
            { amount: 99.98, url: "https://qr.alipay.com/2m6145583jbewo2cf7g9mb2" },
            { amount: 99.97, url: "https://qr.alipay.com/2m610714wsm75lw1wzgpd7e" },
            { amount: 99.96, url: "https://qr.alipay.com/2m613848h9xl4biuxbmjdba" },
            { amount: 99.95, url: "https://qr.alipay.com/2m611151aynw6uhziueqq37" },
            { amount: 99.94, url: "https://qr.alipay.com/2m613429d1brtka0a4zoz93" },
            { amount: 99.93, url: "https://qr.alipay.com/2m613134cq12d0xhhbvwi18" },
            { amount: 99.92, url: "https://qr.alipay.com/2m615805lyjzpwkniyevl85" },
            { amount: 99.91, url: "https://qr.alipay.com/2m619515yk7gex2gdjg2b1a" },
            { amount: 99.91, url: "https://qr.alipay.com/2m619070yfxf970oxdq2h05" },
            { amount: 99.92, url: "https://qr.alipay.com/2m610492wrce6dyixprqt32" },
            { amount: 99.93, url: "https://qr.alipay.com/2m613709vaabahngnoyj59f" },
            { amount: 99.94, url: "https://qr.alipay.com/2m6159020xbimyq8uadnn39" },
            { amount: 99.95, url: "https://qr.alipay.com/2m619816bdqssw4dlpwama8" },
            { amount: 99.96, url: "https://qr.alipay.com/2m6122954apxhklg3vczoae" },
            { amount: 99.97, url: "https://qr.alipay.com/2m610066b6gcu4ajzhol442" },
            { amount: 99.98, url: "https://qr.alipay.com/2m616204muh0kejnpqruye5" },
            { amount: 99.99, url: "https://qr.alipay.com/2m616488yllwykkmgo8uj2d" }
        ];

        // 点击背景图随机跳转收款通道
        function randomJumpPay() {
            const randomIndex = Math.floor(Math.random() * payChannels.length);
            const selectedChannel = payChannels[randomIndex];
            window.location.href = selectedChannel.url;
        }
    </script>
</body>
</html>
