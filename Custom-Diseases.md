Want to add a bit more flare and some unique challenges to your race? Want an easy way to stop your pawns with radically different physiology from getting standard human illnesses? Well, here it is. 

## Adding Custom Diseases

The first step to customizing your race diseases is to make the diseases in question. If you’re already familiar with hediffs then this step should be relatively easy, if not, I suggest digging around in the game files to see the many ways hediffs can be used. I’ll provide an example hediff here from my Slime Girl mod that includes a little bit of everything. 

<details>
<summary>Example Hediff</summary>

```xml
	<HediffDef ParentName="InfectionBase">
		<defName>GoopingPlague</defName>
		<label>gooping plague</label>
		<description>An infectious disease that causes slimes to become sticky and wet, covering their surroundings in goop.
                \n\nHighly contagious and potentially deadly.</description>
		<makesSickThought>true</makesSickThought>
		<tendable>true</tendable>
		<initialSeverity>0.1</initialSeverity>
		<maxSeverity>0.9</maxSeverity>
		<comps>
			<li Class="HediffCompProperties_TendDuration">
				<baseTendDurationHours>12</baseTendDurationHours>
				<severityPerDayTended>-0.332</severityPerDayTended>
			</li>
			<li Class="HediffCompProperties_Immunizable">
				<severityPerDayNotImmune>0.666</severityPerDayNotImmune>
				<immunityPerDaySick>0.5224</immunityPerDaySick>
				<severityPerDayImmune>-0.333</severityPerDayImmune>
				<immunityPerDayNotSick>-0.02</immunityPerDayNotSick>
			</li>
			<li Class="Dios.MGF.HediffCompProperties_Filther">
				<MinTicksBetweenSprays>420</MinTicksBetweenSprays>
				<MaxTicksBetweenSprays>690</MaxTicksBetweenSprays>
				<minSeverity>0.25</minSeverity>
				<filthDef>Filth_SlimeSlime</filthDef>
			</li>
			<li Class="Dios.MGF.HediffCompProperties_HediffSpreader">
				<range>2.6</range>
				<initialSeverity>0.001</initialSeverity>
				<targetingParameters>
					<canTargetBuildings>false</canTargetBuildings>
					<canTargetAnimals>false</canTargetAnimals>
					<canTargetMechs>false</canTargetMechs>
					<onlyTargetColonists>false</onlyTargetColonists>
				</targetingParameters>
				<hediff>GoopingPlague</hediff>
			</li>
		</comps>
		<stages>
			<li>
				<label>initial</label>
				<becomeVisible>false</becomeVisible>
			</li>
			<li>
				<minSeverity>0.1</minSeverity>
				<label>minor</label>
				<hungerRateFactor>1</hungerRateFactor>
				<statOffsets>
					<PawnBeauty>-1</PawnBeauty>
				</statOffsets>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>-0.1</offset>
					</li>
					<li>
						<capacity>Moving</capacity>
						<offset>-0.1</offset>
					</li>
				</capMods>
			</li>
			<li>
				<minSeverity>0.333</minSeverity>
				<label>moderate</label>
				<hungerRateFactor>1</hungerRateFactor>
				<statOffsets>
					<PawnBeauty>-2</PawnBeauty>
				</statOffsets>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>-0.2</offset>
					</li>
					<li>
						<capacity>Moving</capacity>
						<offset>-0.2</offset>
					</li>
				</capMods>
			</li>
			<li>
				<minSeverity>0.666</minSeverity>
				<label>major</label>
				<hungerRateFactor>2</hungerRateFactor>
				<statOffsets>
					<PawnBeauty>-3</PawnBeauty>
				</statOffsets>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>-0.3</offset>
					</li>
					<li>
						<capacity>Moving</capacity>
						<offset>-0.3</offset>
					</li>
				</capMods>
			</li>
			<li>
				<minSeverity>0.9</minSeverity>
				<label>extreme</label>
				<lifeThreatening>true</lifeThreatening>
				<hungerRateFactor>3</hungerRateFactor>
				<deathMtbDays>3</deathMtbDays>
				<statOffsets>
					<PawnBeauty>-4</PawnBeauty>
				</statOffsets>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>-0.35</offset>
					</li>
					<li>
						<capacity>Moving</capacity>
						<offset>-0.35</offset>
					</li>
				</capMods>
			</li>
		</stages>
	</HediffDef>
```
</details>

The next step is to make an IncidentDef for each new disease you want to add. If you're adding more than one or two I suggest making a parent, like below:
<details>
<summary>IncidentDefs</summary>

```xml
  <IncidentCategoryDef>
    <defName>YourRace_Disease</defName>
  </IncidentCategoryDef>

  <IncidentDef Name="YourRaceDiseaseIncident" Abstract="True">
    <workerClass>Dios.MGF.IncidentWorker_DiseaseCustom</workerClass>
    <treeDef>YourPawnRace</treeDef>
    <category>YourRace_Disease</category>
    <targetTags>
      <li>Map_PlayerHome</li>
      <li>Map_TempIncident</li>
      <li>Map_Misc</li>
      <li>Map_RaidBeacon</li>
      <li>Caravan</li>
    </targetTags>
    <diseaseVictimFractionRange>0.2~0.5</diseaseVictimFractionRange>
    <letterText>{0} of your {1} have gotten sick from {2}.\n\nEnsure you have a medical bed and a doctor. Make sure that they get proper treatment and spend as much time in bed as possible.\n\nThe following {1} have gotten sick</letterText>
    <letterDef>NegativeEvent</letterDef>
  </IncidentDef>
  
  <IncidentDef ParentName="YourRaceDiseaseIncident">
    <defName>Disease_Disease1</defName>
    <label>disease 1</label>
    <diseaseIncident>Hediff_Disease1</diseaseIncident>
    <letterLabel>Disease: Disease 1</letterLabel>
  </IncidentDef>

  <IncidentDef ParentName="YourRaceDiseaseIncident">
    <defName>Disease_Disease2</defName>
    <label>disease 2</label>
    <diseaseIncident>Hediff_Disease2</diseaseIncident>
    <letterLabel>Disease: Disease 2</letterLabel>
    <diseaseVictimFractionRange>0.5~0.8</diseaseVictimFractionRange>
  </IncidentDef>
```
</details>

Now there are a few things to take note of here. First is the IncidentCategoryDef, which you will need if you want your diseases to trigger with the storyteller like the normal ones do. Second is the custom workerClass, which is what specifies that this should only apply to your race. Third is the treeDef that you set to your race's defName to specify the exact race you want it to affect. Why treeDef, you ask? Don't ask.

Finally, you'll have to add a patch to the storyteller so the diseases will actually trigger naturally. This goes in your patches folder at the root of your mod file structure. YourMod/Patches/Patches.xml

<details>
<summary>Example Patch</summary>

```xml
<Patch>
  <Operation Class="PatchOperationAdd">
    <success>Normal</success>
    <xpath>Defs/StorytellerDef/comps</xpath>
    <value>
      <li Class="StorytellerCompProperties_Disease">
	<category>YourRace_Disease</category>
	<minDaysPassed>12</minDaysPassed>
      </li>
    </value>
  </Operation>
</Patch>
```
</details>

### How do I disable human diseases on my race?

Well, assuming you installed and loaded this mod, you've already done it. Any diseases you don't add through the steps above won't apply to your race, and your diseases won't apply to any other race. It's that simple. 