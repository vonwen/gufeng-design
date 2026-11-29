# 项目集成与验证

| 目标 | 现有入口 |
|---|---|
| 角色、战斗出生与关卡 | `data/characters.json`、`data/battles/*.json`、`game/states/world_map.py`、`game/states/battle.py` |
| 探索与东市 NPC | `data/worlds/*.json`、`world/freeform_map.py`、`world/east_market.py`、`game/states/exploration_freeform.py`、`game/states/loading.py` |
| 对话 | `data/dialogues/*.json`、`data/dialogues/east_market/*.json`、`game/states/dialogue.py`、`render/market_dialogue.py` |
| 货册与装备 | `data/items.json`、`data/shops.json`、`world/inventory.py`、`world/shop.py`、`game/states/shop.py`、`render/shop_catalogue.py`、`game/states/equipment.py` |
| 锻造、等级、箭种和战马 | `data/forge_recipes.json`、`world/progression.py`、`game/core/game.py` 和战斗状态 |
| 画风与 HUD | `render/theme.py`、`render/ink.py`、`render/hud.py`、`assets/ui/` |
| 剧情与持久化 | `data/quests.json`、`story/`、`save/` |

角色、关卡和物品使用稳定 ID；优先沿用已入档的 ID。素材登记用语义化英文文件名，标题和描述留中文。地图景深按角色脚点排序。掌柜脚点放在可走街面，留出靠近和交谈空间，减少行人抢占交易提示。验证来回门洞与出生点，避免落点落在门洞触发区而来回切换。

对话、买卖和锻造各自核对正常、取消和失败路径。用不足金币、不足材料、背包满、等级不足、已拥有和卸下战马的场景检查状态一致。确认高级装备只能通过指定途径获得，购买接口也遵守限制。测试装备后的远射距离、耗箭、战斗奖励与读档恢复。核对生成资源是否被实际打包，而非只在编辑目录里存在。

若源文件是 ZIP，索引脚本只读取 ZIP 成员；不运行归档里的代码。需要重建随附索引时，对希望覆盖的版本分别运行 `--dump`，合并结果时保留各条目的版本字段。概念图和剧情不能单凭文件名宣称已在游戏中使用。若用户公开分享，保留独立的资产授权说明和来源记录。
