### EGA Modified .tsx/.ts files
* `MostSevereConsequences.tsx`  -- probably no additional mods needed at this time
  * updated to reflect new attribute names and types
  * layout altered

* `types.ts` -- cleanup still needed
  * updated to add/remove `VariantRecordAttributes`
  * clean up still needed for this and other record attributes (probably should wait until other record types are fixed)
  * in particular for variants: `transcript_consequence_summary` attribute needs to be removed but has references in other components (`VariantTranscriptConsequencesSummary`) that are no longer necessary
    - **I removed `VariantTranscriptConsequencesSummary` component in c7ae697? -CK**
  * updated `GeneRecordAttributes`

* `RecordUI.tsx`
   * commented out check on `is_annotated` to produce different record heading
   * this check is no longer necessary 
   * **I removed this wrapper in c7ae697 -CK**

* `RecordMainCategorySection.tsx`
  * commented out reference to `VariantTranscriptConsequencesSummary`; should be removed
  * also related lines 208-215
  * **I removed reference in c7ae697 -CK**

* `VariantRecordHeading.tsx`  -- probably no additional mods needed at this time
  * removed references to removed attributes
  * refactored layout, especially `ADSPQCDisplay` component

* `GeneRecordHeading.tsx` 
  * updated attribute names for genetic evidence for ad flags
  * commented out embeded igv browser

***

### Website Bugs?! / Needed Fixes

* `record` visible (as defined in `individuals.txt`) attributes are assumed to be tables and throw an error precluding page load
  * e.g., `cadd_phred_score` -- currently set to `record-internal` in `individuals.txt` to allow page load; will need to alter that to `record` to debug

* `Record Tables`
  * paging? record tallies not showing if result is not paged (or sign of another bug?) (**fixed** in a04797a)
  * p-value filters
    * drag performance poor / "sticky" (**fixed** in ed5b2d8)
    * difficult/impossible to move drag bar to include minimum value (allow select outside of minimum?) (**fixed** in ed5b2d8)
    * x-axis label should be: -log10 p-value (**fixed** in ed5b2d8)
    * x-axis tick labels should be positive (**fixed** in ed5b2d8)
    * possibly make x-axis range dynamic (e.g., set minimum to: min obs -log10 pvalue in the table - 0.5) (**fixed** in ed5b2d8)
  *  "No variants meet the default p-value cutoff for genome-wide significance..." does not display when table is `defaultOpen` (see `2:234560131:G:A_rs188392327`) until the section is closed and then reopened (**fixed** in ed5b2d8)
     * also this variant is a good example for the "difficult/impossible to move drag bar to include minimum value" bug reported above
  * "No variants meet the default p-value cutoff for genome-wide significance..." when you filter on text phrase that is not matched; not sure if that is the behavior we want; should discuss
  * inline bar-charts (e.g., allele frequencies) -- switch the colors, making the lighter one the values -- (**fixed** in initial branch integration)

* `Motif Consequences` table rendering error
  * see: `app/record/variant/1:68742147:A:G_rs542665189#motif_consequences`

   > uncaught Error: Objects are not valid as a React child (found: object with keys {icon, type, color, value}). If you meant to render a collection of children, use an array instead.`
>     `in div (created by TdComponent)`
>     `in TdComponent (created by ReactTable)`
>     `in div (created by TrComponent)`
>     `in TrComponent (created by ReactTable)`
>     `in div (created by TrGroupComponent)`
>     `in TrGroupComponent (created by ReactTable)`
>     `in div (created by Tbody)

     * problem may be related to `motif_score_change`; uncertain

* `Transcript Consequences` table on Variant Page
  * Coding? check is not showing (this is probably an issue in the query)
  * results are supposed to be ordered by rank ASC; check qeury

***

### DB Bugs / Need Fixes

* `Tuning Indexes`
  * to speed up LocusZoom GWASService: Results.VariantGWAS on protocol_app_node_id, 'chr' || split_part(variant_record_primary_key, ':',1)::text, and possibly position

* `NIAGADS.Variant`
  * sequence alleles for deletions may be wrong b/c length check was based
on alt instead of norm alt. corrected in `VariantAnnotator` PERL lib and in real-time generated alleles from AnnotatedVDB, need
to patch db (both sequence and display alleles)
    * can possible use `display_allele_attributes('GTTT','TT', 'GT', 'T',196994570)` SQL function to facilitate patching

* Missing `SRes.ExternalDatabases`
  * need to add in external datatabase to the GenomicsDB for `gnomAD`  and `ESP` so can join on version for allele frequency table

* `AnnotatedVDB`
  * `ea`/`aa` in allele frequencies are not from 1000genomes but from `NHLBI-Exome Sequencing Project (ESP)`
     * patch AnnotationDB by iterating over and fixing allele_frequencies field
     * correct loading scripts
     * will need to update website queries, which currently correct the error in real-time

  * update loading scripts to do lookups of internal Ensembl motif ids (motif regulatory consequences) during load so do not have to require storage of huge motif database (current solution)

* Future review
  * NHGRI GWAS SNP x SNP interactions from the NHGRI GWAS catalog (currently skipped)
    
