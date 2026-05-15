# Flow Critical Path (No-Miss Audit)

```mermaid
flowchart LR
  A[account_hub] --> B[map]
  B --> C[battle]
  C --> D[economy]
  D --> E[rank]
  E --> F[activity_task]
  F --> G[progression]
  G --> H[social]
```

## Coverage Gate
- total_critical_screens: 120
- assigned_family_rows: 120
- unassigned_rows: 0
- family_groups_present: 5

### account_hub (56)
| screen_key | evidence |
|---|---|
| accountloginui | `assets/ab/assets_resources_ui_accountloginui.prefab.ab` |
| annualactivitymainplaypage | `assets/ab/assets_resources_ui_annualactivitymainplaypage.prefab.ab` |
| annualactivitymainui | `assets/ab/assets_resources_ui_annualactivitymainui.prefab.ab` |
| annualactivitytotalmainpage | `assets/ab/assets_resources_ui_annualactivitytotalmainpage.prefab.ab` |
| battlemainpvpwidget | `assets/ab/assets_resources_ui_battlemainpvpwidget.prefab.ab` |
| battlemainspecialui | `assets/ab/assets_resources_ui_battlemainspecialui.prefab.ab` |
| battlemainui | `assets/ab/assets_resources_ui_battlemainui.prefab.ab` |
| battlemysticalgrottomainpage | `assets/ab/assets_resources_ui_battlemysticalgrottomainpage.prefab.ab` |
| battleroyalmainpage | `assets/ab/assets_resources_ui_battleroyalmainpage.prefab.ab` |
| battlewuguanmainpage | `assets/ab/assets_resources_ui_battlewuguanmainpage.prefab.ab` |
| bountymainui | `assets/ab/assets_resources_ui_bountymainui.prefab.ab` |
| bzmjmainui | `assets/ab/assets_resources_ui_bzmjmainui.prefab.ab` |

### map (13)
| screen_key | evidence |
|---|---|
| jianghubossrankawardpage | `assets/ab/assets_resources_ui_jianghubossrankawardpage.prefab.ab` |
| jianghumission | `assets/ab/assets_resources_config_spriteconfig_uiraw_jianghumission.prefab.ab` |
| jianghushopui | `assets/ab/assets_resources_ui_jianghushopui.prefab.ab` |
| jianghutaskcommitthingui | `assets/ab/assets_resources_ui_jianghutaskcommitthingui.prefab.ab` |
| jianghutaskfinishui | `assets/ab/assets_resources_ui_jianghutaskfinishui.prefab.ab` |
| jianghutaskgetui | `assets/ab/assets_resources_ui_jianghutaskgetui.prefab.ab` |
| jianghutaskmingame | `assets/ab/assets_resources_config_spriteconfig_uiraw_jianghutaskmingame.prefab.ab` |
| jianghutaskresultui | `assets/ab/assets_resources_ui_jianghutaskresultui.prefab.ab` |
| jianghutasktalkui | `assets/ab/assets_resources_ui_jianghutasktalkui.prefab.ab` |
| skillmapdetailsui | `assets/ab/assets_resources_ui_skillmapdetailsui.prefab.ab` |
| skillmappage | `assets/ab/assets_resources_ui_skillmappage.prefab.ab` |
| skillmaptipui | `assets/ab/assets_resources_ui_skillmaptipui.prefab.ab` |

### battle (40)
| screen_key | evidence |
|---|---|
| baizhanmijing | `assets/ab/assets_resources_config_spriteconfig_uiraw_baizhanmijing.prefab.ab` |
| battlebianshenpage | `assets/ab/assets_resources_ui_battlebianshenpage.prefab.ab` |
| battlebzmjpage | `assets/ab/assets_resources_ui_battlebzmjpage.prefab.ab` |
| battleemojipage | `assets/ab/assets_resources_ui_battleemojipage.prefab.ab` |
| battlegmui | `assets/ab/assets_resources_ui_battlegmui.prefab.ab` |
| battlegodtreepage | `assets/ab/assets_resources_ui_battlegodtreepage.prefab.ab` |
| battleguardblitzpage | `assets/ab/assets_resources_ui_battleguardblitzpage.prefab.ab` |
| battlehelllevelpage | `assets/ab/assets_resources_ui_battlehelllevelpage.prefab.ab` |
| battlejianghubosspage | `assets/ab/assets_resources_ui_battlejianghubosspage.prefab.ab` |
| battlejianghuescortpage | `assets/ab/assets_resources_ui_battlejianghuescortpage.prefab.ab` |
| battlejianghuzhenyaopage | `assets/ab/assets_resources_ui_battlejianghuzhenyaopage.prefab.ab` |
| battlemenkewidget | `assets/ab/assets_resources_ui_battlemenkewidget.prefab.ab` |

### economy (9)
| screen_key | evidence |
|---|---|
| annualactivitybuystamui | `assets/ab/assets_resources_ui_annualactivitybuystamui.prefab.ab` |
| annualactivityzlbuylvui | `assets/ab/assets_resources_ui_annualactivityzlbuylvui.prefab.ab` |
| annualactivityzlbuyui | `assets/ab/assets_resources_ui_annualactivityzlbuyui.prefab.ab` |
| holidayfestivalzlbuylvui | `assets/ab/assets_resources_ui_holidayfestivalzlbuylvui.prefab.ab` |
| holidayfestivalzlbuyui | `assets/ab/assets_resources_ui_holidayfestivalzlbuyui.prefab.ab` |
| shopgroupgiftbagui | `assets/ab/assets_resources_ui_shopgroupgiftbagui.prefab.ab` |
| wuguanbuynumui | `assets/ab/assets_resources_ui_wuguanbuynumui.prefab.ab` |
| wuguanbuyslotui | `assets/ab/assets_resources_ui_wuguanbuyslotui.prefab.ab` |
| xdxdbuyskillshopui | `assets/ab/assets_resources_ui_xdxdbuyskillshopui.prefab.ab` |

### activity_task (2)
| screen_key | evidence |
|---|---|
| annualactivityredbagpage | `assets/ab/assets_resources_ui_annualactivityredbagpage.prefab.ab` |
| holidaylimitredbagui | `assets/ab/assets_resources_ui_holidaylimitredbagui.prefab.ab` |
