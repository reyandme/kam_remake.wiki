#### Dynamic Mission Script Types


There are several KMR types that could be used in the Mission Dynamic scripts and that are required for some [Actions](https://github.com/reyandme/kam_remake/wiki/MissionScriptsDynamicActions) or [Events](https://github.com/reyandme/kam_remake/wiki/MissionScriptsDynamicEvents).



```
TIntegerArray = array of Integer
```
```
TAnsiStringArray = array of AnsiString
```
```
TByteSet = set of Byte
```
```
TKMPoint = record 
  X,Y: Integer; 
end;
```
```
TKMGroupType = (gtNone, gtAny, gtMelee, gtAntiHorse, gtRanged, gtMounted)
```
```
TKMGroupTypeSet = set of TKMGroupType
```
```
TKMDirection = (dirNA, dirN, dirNE, dirE, dirSE, dirS, dirSW, dirW, dirNW)
```
```
TKMDeliveryMode = (dmClosed, dmDelivery, dmTakeOut)
```
```
TKMWoodcutterMode = (wmChopAndPlant, wmChop, wmPlant)
```
```
TKMHandHouseLock = (hlNone, hlDefault, hlBlocked, hlGranted)
```
```
TKMTerrainPassability = (tpNone, tpWalk, tpWalkRoad, tpBuildNoObj, tpBuild, tpMakeRoads, tpCutTree, tpFish, tpCrab, tpWolf, tpElevate, tpWorker, tpOwn, tpFactor)
```
```
TKMAIDefencePosType = (dtFrontLine, dtBackLine)
```
```
TKMAIAttackType = (aatOnce, aatRepeating)
```
```
TKMAIRepairMode = (rmNone, rmRepairNever, rmRepairAlways, rmRepairManual)
```
```
TKMAIAttackTarget = (attClosestUnit, attClosestBuildingFromArmy, attClosestBuildingFromStartPos, attCustomPosition)
```
```
TKMArmyType = (atIronThenLeather, atLeather, atIron, atIronAndLeather)
```
```
TKMAIAttackInfo = record
  UID: Integer; 
  AttackType: TKMAIAttackType; 
  HasOccured: Boolean; 
  Delay: Cardinal; 
  TotalMen: Integer; 
  MeleeGroupCount: Integer; 
  AntiHorseGroupCount: Integer; 
  RangedGroupCount: Integer; 
  MountedGroupCount: Integer; 
  RandomGroups: Boolean; 
  Target: TKMAIAttackTarget; 
  CustomPosition: TKMPoint; 
end
```
```
TKMDefencePositionInfo = record
  UID: Integer;  
  X, Y: Integer;  
  Radius: Integer;  
  GroupID: Integer;  
  Dir: TKMDirection; 
  GroupType: TKMGroupType;  
  PositionType: TKMAIDefencePosType;  
end
```
```
TKMFieldType = (ftNone, ftRoad, ftCorn, ftWine)
```
```
TKMHouseType = (htNone, htAny, 
  htArmorSmithy,     htArmorWorkshop,   htBakery,        htBarracks,      htButchers,
  htCoalMine,        htFarm,            htFishermans,    htGoldMine,      htInn,
  htIronMine,        htIronSmithy,      htMarket,        htMetallurgists, htMill,
  htQuarry,          htSawmill,         htSchool,        htSiegeWorkshop, htStables,
  htStore,           htSwine,           htTannery,       htTownHall,      htWatchTower,
  htWeaponSmithy,    htWeaponWorkshop,  htVineyard,      htWoodcutters    )
```
```
TKMHouseTypeSet = set of TKMHouseType
```
```
TKMGroupOrder = (goNone, goWalkTo, goAttackHouse, goAttackUnit, goStorm)
```
``` 
TKMUnitType = (utNone, utAny,
    utSerf,          utWoodcutter,    utMiner,         utAnimalBreeder,
    utFarmer,        utLamberjack,    utBaker,         utButcher,
    utFisher,        utWorker,        utStoneCutter,   utSmith,
    utMetallurgist,  utRecruit,
    utMilitia,      utAxeFighter,   utSwordsman,     utBowman,
    utArbaletman,   utPikeman,      utHallebardman,  utHorseScout,
    utCavalry,      utBarbarian,
    utPeasant,      utSlingshot,    utMetalBarbarian,utHorseman,
    utWolf,         utFish,         utWatersnake,   utSeastar,
    utCrab,         utWaterflower,  utWaterleaf,    utDuck)
```
``` 
TKMHouseType = (htNone, htAny, 
      htArmorSmithy,     htArmorWorkshop,   htBakery,        htBarracks,      htButchers,
      htCoalMine,        htFarm,            htFisherHut,     htGoldMine,      htInn,
      htIronMine,        htIronSmithy,      htMarketplace,   htMetallurgists, htMill,
      htQuary,           htSawmill,         htSchool,        htSiegeWorkshop, htStables,
      htStore,           htSwine,           htTannery,       htTownHall,      htWatchTower,
      htWeaponSmithy,    htWeaponWorkshop,  htWineyard,      htWoodcutters    )
```
```
TKMGroupOrder = (goNone, goWalkTo, goAttackHouse, goAttackUnit, goStorm)
```
```
TKMAudioFormat = (afWav, afOgg)
```
```
TKMTerrainTileBrief = record 
  X,Y: Byte;
  Terrain: Word;
  Rotation: Byte;
  Height: Byte;
  Obj: Word;
  UpdateTerrain,UpdateRotation,UpdateHeight,UpdateObject: Boolean;
end')
```
```
TKMAIAttackTarget = (
  attClosestUnit, 
  attClosestBuildingFromArmy, 
  attClosestBuildingFromStartPos, 
  attCustomPosition
)
```
```
TKMArmyType = (
  atIronThenLeather,
  atLeather,
  atIron,
  atIronAndLeather
)
```
```
TKMMissionDifficulty = (mdNone, mdEasy3, mdEasy2, mdEasy1, mdNormal, mdHard1, mdHard2, mdHard3)
```
```
TKMMissionDifficultySet = set of TKMMissionDifficulty
```
```
TKMTileOverlay = (toNone, toDig1, toDig2, toDig3, toDig4, toRoad)
```
```
TKMTerrainKind = (
      tkCustom,       tkGrass,        tkMoss,         tkPaleGrass, tkCoastSand,
      tkGrassSand1,   tkGrassSand2,   tkGrassSand3,   tkSand,      tkGrassDirt,
      tkDirt,         tkCobbleStone,  tkGrassyWater,  tkSwamp,     tkIce,
      tkSnowOnGrass,  tkSnowOnDirt,   tkSnow,         tkDeepSnow,  tkStone,
      tkGoldMount,    tkIronMount,    tkAbyss,        tkGravel,    tkCoal,
      tkGold,         tkIron,         tkWater,        tkFastWater, tkLava)
```
```
TKMTileMaskKind = (mkNone, mkSoft1, mkSoft2, mkSoft3, mkStraight)
```