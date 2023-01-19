## Information which is captured by the metadata wizard

### general (Page 1)
* ~~custodian~~ (openMINDS `Person`, property of `DatasetVersion`) - Get from Curation Request
  * firstName
  * lastName
  * affiliation
  * email
  * orcid
* contactperson (openMINDS `Person`, but not a property of any openMINDS schema. This is just used for correspondence)
  * contactinfo
    * firstName
    * lastName
    * email
* datasetinfo (form object)
  * datasetTitle `fullName` is property of `DatasetVersion`
  * ~~summary~~ ( get from Data Descriptor)

### datasetinfo (Page 2)
  * dataType `dataType` is property of `DatasetVersion`. should be a controlledTerm, `SemanticDataType`
  * ~~sharedAlready~~
    * ~~sharedAlready~~
    * ~~DOI~~
  * ~~versions~~ (Curation Request)
    * ~~versions~~ (Curation Request)
    * ~~versionDOI~~ (Curation Request)
    * ~~versionInnovation~~ (Curation Request)
  * ~~dataCollection~~
  * embargo 
    * embargo `accessibility` is property of `DatasetVersion`. Embargo true|false maps to "under embargo" or "free access".
    * releaseDate `releaseDate` is property of `DatasetVersion`
  * license `license` is property of `DatasetVersion`

### fundingAndAffiliation (Page 3)
  * ~~affiliation~~
    * ~~affiliation~~
    * ~~taskID~~
    * ~~component~~
    * ~~fundingPhase~~
  * funding `funding` is property of `DatasetVersion`.
    * funder `funder` is property of `Funding`.
    * grantID `awardNumber` is property of `Funding`.

### contributors (Page 4)
  * contributors (`Person`) `author` is property of `dataset` unless specific for one dataset version
    * firstName - `givenName` is property of `Person`
    * lastName - `familyName` is property of `Person`
    * orcid - `digitalIdentifier` is property of `Person`
    * email - `contactInformation` is property of `Person`
    * affiliation - `affiliation` is property of `Person`
  * otherContributors `otherContribution` is property of `DatasetVersion`.
    * firstName - `givenName` is property of `Person` is a property of `Contribution`
    * lastName - `familyName` is property of `Person` is a property of `Contribution`
    * orcid - `digitalIdentifier` is property of `Person` is a property of `Contribution`
    * email - `contactInformation` is property of `Person` is a property of `Contribution`
    * affiliation - `affiliation` is property of `Person` is a property of `Contribution`
    * contributionType - `contributionType` is a property of `Contribution`
  * publications `relatedPublication` is property of `DatasetVersion`.
    * pubTitle - not in KG
    * pubURL - `relatedPublication` is property of `DatasetVersion`. This is DOI, not URL

### experiment (Page 5)
  * subjectExpMetadata (form object)
    * subjectsExist (file)
  * datasetExpMetadata              (form object)
    * experimentalApproach `experimentalApproach` property of `DatasetVersion`
    * preparationTypeIntro (wizard text)
    * preparationType `preparationDesign` is property of `DatasetVersion` - preparationType is controlled term
    * techniqueIntro (wizard text)
    * technique `technique` is a property of `DatasetVersion`
    * keywordsIntro (wizard text)
    * keywords `keywords` is property of `DatasetVersion`)


## Controlled terms that are included in various places:
* PreparationType
* Technique
* ContributionType
* ExperimentalApproach
* SemanticDataType

Todo: Add controlled terms for study target:
* /controlledTerms/SubcellularEntity
* /controlledTerms/Handedness
* /controlledTerms/GustatoryStimulusType
* /controlledTerms/BreedingType
* /controlledTerms/Species
* /controlledTerms/MolecularEntity
* /controlledTerms/Organ
* /controlledTerms/ElectricalStimulusType
* /controlledTerms/VisualStimulusType
* /controlledTerms/BiologicalOrder
* /controlledTerms/TermSuggestion
* /controlledTerms/BiologicalSex
* /controlledTerms/Disease
* /controlledTerms/TactileStimulusType
* /controlledTerms/OpticalStimulusType
* /controlledTerms/DiseaseModel
* /controlledTerms/UBERONParcellation
* /controlledTerms/GeneticStrainType
* /controlledTerms/AuditoryStimulusType
* /controlledTerms/CellCultureType
* /controlledTerms/CellType
* /controlledTerms/OlfactoryStimulusType
* /sands/CustomAnatomicalEntity
* /sands/ParcellationEntity
* /sands/ParcellationEntityVersion