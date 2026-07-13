# 🎮 坦克大战 Tank Battle

一个使用原生 HTML5 Canvas + JavaScript 实现的经典坦克大战小游戏。

## 在线试玩

开启 GitHub Pages 后，访问：

```
https://你的用户名.github.io/tank-battle/
```

## 本地运行

直接双击 `index.html`，或在终端运行：

```bash
# 使用 Python 简单启动本地服务器
python -m http.server 8000
```

然后在浏览器打开 `http://localhost:8000`。

## 操作说明

| 按键 | 功能 |
|------|------|
| `W` / `↑` | 向上移动 |
| `S` / `↓` | 向下移动 |
| `A` / `←` | 向左移动 |
| `D` / `→` | 向右移动 |
| `空格` | 射击 |
| `R` | 游戏结束后重新开始 |

## 游戏规则

- 控制绿色玩家坦克，保护底部的 🦅 基地。
- 击毁红色敌方坦克获得分数（+100 分）。
- 砖墙可以被子弹摧毁，钢墙不可摧毁。
- 基地被毁或生命耗尽则游戏结束。

## 技术栈

- HTML5 Canvas
- 原生 JavaScript（无外部依赖）
- 内嵌 CSS

## 许可证

MIT
