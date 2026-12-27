# SeraphicRite 案例笔记

- 路线 B（逐帧烘焙）主资产：5268v / 7930t / 5 材质 / 14 clips。
- 附件：WingsBot/WingsMid/WingsUp/Level11，合计 2431v / 3680t。
- 关键教训：身体与刚性附件必须同一动画源；`Shader.Find("Owlcat/Unlit")` 可能返回 null；去透明化需同时处理 keywords。
- 详细验收矩阵与踩坑清单见 `SKILL.md` 第 8、9 节。