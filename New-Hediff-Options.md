## HediffComp_HediffSpreader

Adding this comp to your hediff will allow you to infect other nearby pawns with the hediff you specify. If the affected pawn is inside a room, it won't spread to pawns in a different room, allowing you to quarantine the pawn and adding a new unique way to handle outbreaks in your colony. 

<details>
<summary>Example</summary>

```xml
<hediffDef>
    <comps>
      <li Class="Dios.MGF.HediffCompProperties_HediffSpreader">
        <range>2.6</range>
	<initialSeverity>0.001</initialSeverity>
	<hediff>HediffPlague</hediff>
      </li>
    </comps>
</hediffDef>
```
</details>

## HediffComp_Filther

I mostly stole this from MoHAR and just added an initialSeverity field so I can have it not apply during hidden stages. It may or may not be completely redundant since I'm pretty sure you can just put the comp on a stage instead, but I already added it, so here it is. 

<details>
<summary>Example</summary>

```xml
<hediffDef>
    <comps>
      <li Class="Dios.MGF.HediffCompProperties_Filther">
	<MinTicksBetweenSprays>420</MinTicksBetweenSprays>
	<MaxTicksBetweenSprays>690</MaxTicksBetweenSprays>
	<minSeverity>0.25</minSeverity>
	<filthDef>Filth_FilthDef</filthDef>
      </li>
    </comps>
</hediffDef>
```
</details>

## HediffGiver_HediffReplacer

This is a nice simple hediff replacer. One hediff in, one hediff out. I use it to replace the default pregnancy with a custom one on my races, but it should be usable with any hediff. (Custom pregnancy not included)

<details>
<summary>Example</summary>

```xml
<HediffGiverSetDef>
  <defName>YourRace_HediffGiver</defName>
  <hediffGivers>
    <li Class="Dios.MGF.HediffGiver_HediffReplacer">
	<hediffToReplace>PregnantHuman</hediffToReplace>
	<newHediff>PregnantYourRace</newHediff>
    </li>
  </hediffGivers>
</HediffGiverSetDef>
```
</details>