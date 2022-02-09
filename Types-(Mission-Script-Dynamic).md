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
TKMFieldType = (ftNone, ftRoad, ftCorn, ftWine)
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