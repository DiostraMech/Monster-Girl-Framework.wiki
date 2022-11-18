This new raid strategy starts as a simple immediate attack, but as soon as any of your male pawns get downed, the nearest enemy will run in to grab them and take them back home. This adds a unique type of threat to any hostile monster girl factions and requires more careful use of your defending pawns, lest one of them be carried off to unknown horrors. 

This feature is quite simple to enable, and just requires the addition of a DefModExtension on any custom factions you want to use this strategy. 

```xml
<FactionDef>
  <defName>YourFaction</defName>
  <modExtensions>
    <li Class="Dios.MGF.RaidStrategyDefExtension">
      <kidnapMales>true</kidnapMales>
    </li>
  </modExtensions>
</FactionDef> 
```