
                for (var i = 0; i < drops.length; i++) {
                    var char = chars[Math.floor(Math.random() * chars.length)];
                    var x = i * fontSize;
                    var y = drops[i] * fontSize;

                    // 头部亮绿色
                    ctx.fillStyle = '#00ff00';
                    ctx.shadowColor = '#00ff00';
                    ctx.shadowBlur = 10;
                    ctx.fillText(char, x, y);

                    // 拖尾渐暗
                    ctx.shadowBlur = 0;
                    for (var j = 1; j <= 6; j++) {
                        var trailChar = chars[Math.floor(Math.random() * chars.length)];
                        var alpha = Math.max(0.05, 0.4 - j * 0.06);
                        ctx.fillStyle = 'rgba(0, 255, 0, ' + alpha + ')';
                        ctx.fillText(trailChar, x, y - j * fontSize);
                    }

                    if (y > height && Math.random() > 0.975) {
                        drops[i] = 0;
                    }
                    drops[i]++;
                }
            }

            setInterval(draw, 50);

            window.addEventListener('resize', function() {
                width = canvas.width = window.innerWidth;
                height = canvas.height = window.innerHeight;
                columns = Math.floor(width / fontSize);
                drops = [];
                for (var i = 0; i < columns; i++) {
                    drops[i] = 1;
                }
            });
        })();
    </script>

    <script>
        // 打字机效果
        (function() {
            var el = document.querySelector('typewriter');
            var sentences = [
                '大家好，我是帆帆布包',
                '欢迎来到我的个人网站',
                '这里有一些Minecraft资源',
                '欢迎下载资源！！！',
                '如果有问题',
                '请联系 fanfanbubao@outlook.com'
            ];
            var index = 0;
            var charIndex = 0;
            var isDeleting = false;
            var timeout;

            function type() {
                var current = sentences[index];

                if (!isDeleting) {
                    charIndex++;
                    el.textContent = current.substring(0, charIndex);

                    if (charIndex === current.length) {
                        isDeleting = true;
                        timeout = setTimeout(type, 1000);
                    } else {
                        timeout = setTimeout(type, 100);
                    }
                } else {
                    charIndex--;
                    el.textContent = current.substring(0, charIndex);

                    if (charIndex === 0) {
                        isDeleting = false;
                        index = (index + 1) % sentences.length;
                        timeout = setTimeout(type, 300);
                    } else {
                        timeout = setTimeout(type, 50);
                    }
                }
            }

            type();
        })();
    </script>
</body>
</html>