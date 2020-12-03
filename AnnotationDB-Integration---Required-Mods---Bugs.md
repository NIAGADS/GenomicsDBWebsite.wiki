### EGA Modified .tsx/.ts files
* `MostSevereConsequences.tsx`  -- probably no additional mods needed at this time
  * updated to reflect new attribute names and types
  * layout altered

* `types.ts` -- cleanup still needed
  * updated to add/remove `VariantRecordAttributes`
  * clean up still needed for this and other record attributes (probably should wait until other record types are fixed)
  * in particular for variants: `transcript_consequence_summary` attribute needs to be removed but has references in other components (`VariantTranscriptConsequencesSummary`) that are no longer necessary

* `RecordUI.tsx`
   * commented out check on `is_annotated` to produce different record heading depending
   * this check is no longer necessary

* `RecordMainCategorySection.tsx`
  * commented out reference to `VariantTranscriptConsequencesSummary`; should be removed
  * also related lines 208-215

* `VariantRecordHeading.tsx`  -- probably no additional mods needed at this time
  * removed references to removed attributes
  * refactored layout, especially `ADSPQCDisplay` component

***

### Bugs?!

*
