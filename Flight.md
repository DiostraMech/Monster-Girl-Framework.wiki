## Flight

Flight enables your pawn to ignore terrain and obstacle movement speed cost, making it much easier for them to speed through your killboxes. Enabling the feature is quite simple and just requires adding a DefModExtension to your race def.

<details>
<summary>Example</summary>

```xml
<AlienRace.ThingDef_AlienRace ParentName="PawnBase_YourRace">
  <defName>YourRace</defName>
  <modExtensions>
    <li Class="Dios.MGF.AlienRaceExtension">
      <canFly>true</canFly>
    </li>
  </modExtensions>
</AlienRace.ThingDef_AlienRace>
```
</details>

You can also optionally add the new FlightSource tag to your pawn's body parts if you want their ability to fly to be tied to their health.

<details>
<summary>Example</summary>

```xml
<BodyPartDef>
  <defName>YourRaceWing</defName>
  <tags>
    <li>MovingLimbCore</li>
    <li>FlightSource</li>
  </tags>
</BodyPartDef>
```
</details>