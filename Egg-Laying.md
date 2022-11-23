Want to go the way of the platypus and stand out from the rest? Here I'll show you how to lay an egg instead of dealing with all the complications of live birth, using my unreleased harpy mod as an example.

## Things you'll need:
* 1 race comp
* 1 or 2 egg defs
* A custom think tree

## The Race Comp
The first step to adding egg laying is to add the EggLayer comp to your race def as shown here:
<details>
<summary>Comp Example</summary>

```xml
  <AlienRace.ThingDef_AlienRace ParentName="BasePawn">
    <comps>
	<li Class="CompProperties_EggLayer">
            <eggUnfertilizedDef>EggHarpyUnfertilized</eggUnfertilizedDef>
            <eggFertilizedDef>EggHarpyFertilized</eggFertilizedDef>
            <eggLayIntervalDays>20</eggLayIntervalDays>
            <eggCountRange>1~2</eggCountRange>
	    <eggLayFemaleOnly>true</eggLayFemaleOnly> <!--Optional-->
	</li>
    </comps>
  </AlienRace.ThingDef_AlienRace>
```
</details>

Note: You don't *need* to have both a fertilized and unfertilized egg if you don't want to. You can choose one or the other, or both, based on your needs.

## The Egg Defs
Next you'll need to define the egg itself. If you want, the base game has fertilized and unfertilized egg defs you can parent from, but I have chosen to make my own in this example. 
<details>
<summary>Egg Example</summary>

```xml
<Defs>
  <ThingDef Name="HarpyEggBase" Abstract="True">
    <thingClass>ThingWithComps</thingClass>
    <category>Item</category>
    <drawerType>MapMeshOnly</drawerType>
    <graphicData>
      <texPath>Things/Eggs/EggLarge</texPath>
      <graphicClass>Graphic_Single</graphicClass>
    </graphicData>
    <resourceReadoutPriority>Middle</resourceReadoutPriority>
    <useHitPoints>true</useHitPoints>
    <selectable>true</selectable>
    <altitudeLayer>Item</altitudeLayer>
    <stackLimit>1</stackLimit>
    <ingestible>
      <foodType>AnimalProduct</foodType>
      <ingestEffect>EatMeat</ingestEffect>
      <ingestSound>RawMeat_Eat</ingestSound>
      <tasteThought>AteRawFood</tasteThought>
    </ingestible>
    <socialPropernessMatters>true</socialPropernessMatters>
    <statBases>
      <Beauty>0</Beauty>
      <MaxHitPoints>120</MaxHitPoints>
      <Flammability>0.7</Flammability>
      <DeteriorationRate>1</DeteriorationRate>
      <Mass>20</Mass>
      <Nutrition>0.75</Nutrition>
      <FoodPoisonChanceFixedHuman>0.02</FoodPoisonChanceFixedHuman>
    </statBases>
    <tickerType>Rare</tickerType>
    <healthAffectsPrice>false</healthAffectsPrice>
    <comps>
      <li Class="CompProperties_Forbiddable"/>
      <li Class="CompProperties_Rottable">
        <daysToRotStart>60</daysToRotStart>
        <rotDestroys>true</rotDestroys>
        <disableIfHatcher>true</disableIfHatcher>
      </li>
    </comps>
    <alwaysHaulable>true</alwaysHaulable>
    <drawGUIOverlay>true</drawGUIOverlay>
    <rotatable>false</rotatable>
    <pathCost>14</pathCost>
    <allowedArchonexusCount>3</allowedArchonexusCount>
  </ThingDef>

  <ThingDef ParentName="HarpyEggBase">
    <defName>EggHarpyUnfertilized</defName>
    <label>harpy egg (unfert.)</label>
    <description>An unfertilized harpy egg. It can be eaten raw, but it's much, much better cooked.</description>
    <ingestible>
      <preferability>RawBad</preferability>
    </ingestible>
    <thingCategories>
      <li>EggsUnfertilized</li>
    </thingCategories>
    <graphicData>
      <color>(228,185,135)</color>
    </graphicData>
    <statBases>
      <MarketValue>250</MarketValue>
    </statBases>
  </ThingDef>

  <ThingDef ParentName="HarpyEggBase">
    <defName>EggHarpyFertilized</defName>
    <label>harpy egg (fert.)</label>
    <description>A fertilized harpy egg. If all goes well, it should hatch into a chick. It can be eaten raw, but it's much better cooked.</description>
    <tickerType>Normal</tickerType>
    <ingestible>
      <preferability>DesperateOnly</preferability>
    </ingestible>
    <thingCategories>
      <li>EggsFertilized</li>
    </thingCategories>
    <possessionCount>1</possessionCount>
    <graphicData>
      <color>(245,245,245)</color>
    </graphicData>
    <statBases>
      <MarketValue>600</MarketValue>
      <Nutrition>1</Nutrition>
      <DeteriorationRate>1</DeteriorationRate>
    </statBases>
    <comps>
      <li Class="CompProperties_TemperatureRuinable">
        <minSafeTemperature>0</minSafeTemperature>
        <maxSafeTemperature>50</maxSafeTemperature>
        <progressPerDegreePerTick>0.00003</progressPerDegreePerTick>
      </li>
      <li Class="Dios.MGF.CompProperties_HatcherCustom">
        <hatcherDaystoHatch>15</hatcherDaystoHatch>
        <hatcherPawn>Harpy</hatcherPawn>
      </li>
    </comps>
    <allowedArchonexusCount>3</allowedArchonexusCount>
  </ThingDef>
</Defs>
```
</details>

Note: There's a larger egg texture you can use at Things/Eggs/EggLarge if you really don't want to make your own. Just beware, it looks pretty bad.

## The Think Tree
Now that we have our eggs ready, we just have to lay them. This requires a custom thinkTree in the pawn's race def. I've included a custom thinkTree as part of the framework if you just want to slot it in and have it work, but there's also the option of making a custom thinkTree if your race is a little more complex.
<details>
<summary>Using The Included Think Tree</summary>

```xml
  <AlienRace.ThingDef_AlienRace ParentName="BasePawn">
    <race>
      <thinkTreeMain>MonsterGirl_EggLayer</thinkTreeMain>
    </race>
  </AlienRace.ThingDef_AlienRace>
```
</details>

If you want to make a custom thinkTree that works with egg laying you'll need two things. One is the vanilla JobGiver_LayEgg, and the other is the new Dios.MGF.JobGiver_Mate. 
<details>
<summary>Custom Think Nodes</summary>

```xml
        <li Class="ThinkNode_ChancePerHour_Mate">
          <subNodes>
            <li Class="ThinkNode_Tagger">
              <tagToGive>SatisfyingNeeds</tagToGive>
              <subNodes>
                <li Class="Dios.MGF.JobGiver_Mate" />
              </subNodes>
            </li>
          </subNodes>
        </li>

        <li Class="JobGiver_LayEgg" />
```
</details>

By default, races will try to mate around every 12 hours, but this can be customized through the race def. 
Note: Mating is separate from Lovin', and can be used together or alone. Lovin' will currently trigger normal pregnancy, but this is something I'll likely change in the future.
<details>
<summary>Custom Mating Rate</summary>

```xml
  <AlienRace.ThingDef_AlienRace ParentName="BasePawn">
    <race>
      <mateMtbHours>12</mateMtbHours>
    </race>
  </AlienRace.ThingDef_AlienRace>
```
</details>