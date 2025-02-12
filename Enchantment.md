此分类包含了此 Mod 的附魔。

附魔类在 [此处](https://github.com/lingbopro/lingbos-sussy-mod/blob/forge1.20.1/src/main/java/me/lingbopro/sussymod/enchantment) 定义。

---

# 搭方块 _(已移除)_

> [!WARNING]  
> **特性已移除**  
> 此特性（来自提交 [36ae194](https://github.com/lingbopro/lingbos-sussy-mod/commit/36ae1946cae8b5d306e0b6f34e99739ca65c1e4d)）曾预期于 v0.1.1 加入，但已于提交 [752f399](https://github.com/lingbopro/lingbos-sussy-mod/commit/752f399a10b481107b5fd06402ccb4e07eb16293) 移除，未添加到任何版本中。

# 飞起来！

| 属性         |      |
| ------------ | ---- |
| **适用物品** | 武器 |
| **最大等级** | 6    |

**飞起来！（Fly up!）** 是一种附魔，最早于 0.2.0-alpha.1 加入

## 用途

当含此附魔的武器攻击生物时，会使生物向上移动，并使攻击者使用的当前武器冷却 1.5 秒。

生物向上移动使用 `Vec3` 向量，Y 轴向量计算方法为 `0.5 + 0.5 * (1.25 ^ 等级)`
