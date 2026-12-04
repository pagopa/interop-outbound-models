# Changelog

All notable changes to this project will be documented in this file.

## 2.0.0

### Removed

- Removed `contactName` and `contactEmail` from `TemplateInstanceInterfaceMetadataV2` (`EServiceTemplateVersionRefV2.interfaceMetadata`); tags `1`, `2` and both field names are reserved. Breaking change: consumers reading these fields must stop using them. `contactUrl` and `termsAndConditionsUrl` are unchanged.

### Added
- Added `parentTenantId` and `rootTenantId` properties to `TenantV2`
- Added `TenantParentUpdatedV2` message to `TenantEventV2`

## 1.8.27

- Added metadata events with outbound snapshots, validators and binary encoders:
  - `PurposeTitleUpdatedV2`
  - `PurposeDescriptionUpdatedV2`
  - `PurposeTemplatePurposeTitleUpdatedV2`
  - `PurposeTemplatePurposeDescriptionUpdatedV2`
  - `PurposeTemplateTargetDescriptionUpdatedV2`

## 1.8.26

- Bump zod from 3.23.8 to 4.6.6
- Adapted event schemas (`utils.ts` and the `index.ts` of each domain) to the zod 4 API
- Bump vitest from 3.2.6 to 4.1.11

## 1.8.25

- Updated `EServiceDescriptorUpdatedByRevokedDelegationV2` in `EServiceDescriptorRestoredToDraftByRevokedDelegationV2`

## 1.8.24

- Added `EServiceDescriptorUpdatedByRevokedDelegationV2`

## 1.8.23

- Added `DelegatedDescriptorArchivingRequestV2` property to `EServiceDescriptorV2`
- Added `DelegatedEServiceArchivingRequestV2` property to `EServiceV2`
- Added archiving requests events:
  - `EServiceDescriptorArchivingRequestedByDelegateV2`
  - `EServiceDescriptorArchivingRequestRejectedByDelegatorV2`
  - `EServiceDescriptorArchivingRequestApprovedByDelegatorV2`
  - `EServiceDescriptorArchivingRequestCanceledByDelegateV2`
  - `EServiceArchivingRequestCanceledByRevokedDelegationV2`
  - `EServiceDescriptorArchivingRequestCanceledByRevokedDelegationV2`
  - `EServiceArchivingRequestedByDelegateV2`
  - `EServiceArchivingRequestRejectedByDelegatorV2`
  - `EServiceArchivingRequestApprovedByDelegatorV2`
  - `EServiceArchivingRequestCanceledByDelegateV2`

## 1.8.22

- Added `gracePeriodDays` property to `ArchivingScheduleV2`

## 1.8.21

### Added

- Added `MaintenanceTenantRemoteIdDeletedV2` message to `TenantEventV2`
- Added `TenantCertifiedDiscreteAttributeAssignedV2` message to `TenantEventV2`
- Added `TenantCertifiedDiscreteAttributeRevokedV2` message to `TenantEventV2`
- Added `TenantCertifiedDiscreteAttributeUpdatedV2` message to `TenantEventV2`
- Added `TenantRemoteIdAssignedV2` message to `TenantEventV2`
- Added `AttributeCertifiedDiscreteComparatorV2` enum
- Added `EServiceAttributeCertifiedDiscreteConfigV2` with `threshold` and `comparator` properties
- Added `discreteConfig` property to `EServiceAttributeValueV2`
- Added `discreteConfig` property to `EServiceTemplateAttributeValueV2`
- Added `TenantCertifiedDiscreteAttributeV2` with `discreteValue` property
- Added `certifiedDiscreteAttribute` variant to `TenantAttributeV2`
- Added `certifiedDiscreteAttributes` property to `AgreementV1`
- Added `certifiedDiscreteAttributes` property to `AgreementV2`

## 1.8.20

### Added

- Added `ArchivingScheduleV2` message and `ArchivingScopeV2` enum
- Added `archivingSchedule` property to `EServiceDescriptorV2`
- Added `archivingReason` property to `EServiceV2`
- Added `ARCHIVING` and `ARCHIVING_SUSPENDED` states to `EServiceDescriptorStateV2`
- Added archiving scheduled events:
  - `EServiceArchivingScheduled`
  - `EServiceArchivingCanceled`
  - `EServiceArchivingCompleted`
  - `EServiceDescriptorArchivingScheduled`
  - `EServiceDescriptorArchivingCanceled`
  - `EServiceDescriptorArchivingCompleted`
- Added `MaintenanceEServiceDescriptorUnarchivedV2` event

## 1.8.19

### Added

- Add the `EServiceDescriptorAttributeDailyCallsPerConsumerUpdatedV2` event.
- Add the relative serializer, schema and test.

## 1.8.18

### Added

- Added `PurposeTemplateEServiceTemplateLinkedV2` event
- Added `PurposeTemplateEServiceTemplateUnlinkedV2` event
- Added `AsyncExchangePropertiesV2` message
- Added `asyncExchange` property to `EServiceV2` and `EServiceTemplateV2`
- Added `asyncExchangeCallbackInterface` and `asyncExchangeProperties` properties to `EServiceDescriptorV2` and `EServiceTemplateVersionV2`
- Added async exchange callback interface events for `EService`:
  - `EServiceDescriptorAsyncExchangeCallbackInterfaceAdded`
  - `EServiceDescriptorAsyncExchangeCallbackInterfaceUpdated`
  - `EServiceDescriptorAsyncExchangeCallbackInterfaceDeleted`
- Added async exchange callback interface events for `EServiceTemplate`:
  - `EServiceTemplateVersionAsyncExchangeCallbackInterfaceAdded`
  - `EServiceTemplateVersionAsyncExchangeCallbackInterfaceUpdated`
  - `EServiceTemplateVersionAsyncExchangeCallbackInterfaceDeleted`

## 1.8.17

### Restore

- Revert recent changes to ensure stability

## 1.8.16

### Added

- Added `startedAt` property to `ArchivingScheduleV2`

## 1.8.15

### Added

- Added `ArchivingScheduleV2` message and `ArchivingScopeV2` enum
- Added `archivingSchedule` property to `EServiceDescriptorV2`
- Added `archivingReason` property to `EServiceV2`
- Added `ARCHIVING` and `ARCHIVING_SUSPENDED` states to `EServiceDescriptorStateV2`
- Added archiving scheduled events:
  - `EServiceArchivingScheduled`
  - `EServiceArchivingCanceled`
  - `EServiceArchivingCompleted`
  - `EServiceDescriptorArchivingScheduled`
  - `EServiceDescriptorArchivingCanceled`
  - `EServiceDescriptorArchivingCompleted`

## 1.8.14

### Renamed

- Renamed MaintenanceEServiceUpdated event into MaintenanceEServicePersonalDataFlagReset

## 1.8.13

### Added

- Add MaintenanceEServiceUpdated event

## 1.8.12

### Moved selfcareInstitutionType from ExternalId to TenantV2

- Moved `selfcareInstitutionType` property from `ExternalId` to `TenantV2` protobuf model.

## 1.8.11

### Added selfcareInstitutionType to ExternalId on TenantV2

- Added `selfcareInstitutionType` property to `ExternalId` on `TenantV2` protobuf model.

## 1.8.10

### Feature: instanceLabel - fix

## 1.8.9

### Feature: instanceLabel

- Added `instanceLabel` in eservice
- Added `EServiceInstanceLabelUpdatedV2` event

## 1.8.8

### Separated EServiceTemplate attributes from EService attributes

- Created dedicated attribute types for EServiceTemplate: `EServiceTemplateAttributeValueV2`, `EServiceTemplateAttributeV2`, `EServiceTemplateAttributesV2`
- Added test coverage for EServiceTemplate event encoding/decoding

## 1.8.7

### EServiceDescriptorAttributeV2 Refactor

- renamed `dailyCalls` field to `dailyCallsPerConsumer`

## 1.8.6

### Added support for Custom Thresholds in EServiceDescriptor attributes

- Added `dailyCalls` property to `EServiceDescriptorAttributeV2` protobuf model.

## 1.8.5

### Fixed target tenant kind Protobuf

- Fixed target tenant kind Protobuf

## 1.8.4

### Updated purpose template's target tenant kind

- Updated target tenant kind in `PurposeTemplateV2`

## 1.8.3

### Fixed

- Fixed missing declarations of events `RiskAnalysisTemplate*V2`

## 1.8.2

### Added purpose template events about document archiving:

- `RiskAnalysisTemplateDocumentGeneratedV2`
- `RiskAnalysisTemplateSignedDocumentGeneratedV2`

## 1.8.1

### Fixed

- Fixed missing export of events models
- Fixed visibility risk analysis in purpose-template

## 1.8.0

### Added purpose template events:

- `PurposeTemplateAddedV2`
- `PurposeTemplateEServiceLinkedV2`
- `PurposeTemplateEServiceUnlinkedV2`
- `PurposeTemplateDraftUpdatedV2`
- `PurposeTemplateDraftDeletedV2`
- `PurposeTemplatePublishedV2`
- `PurposeTemplateUnsuspendedV2`
- `PurposeTemplateSuspendedV2`
- `PurposeTemplateArchivedV2`
- `PurposeTemplateAnnotationDocumentAddedV2`
- `PurposeTemplateAnnotationDocumentDeletedV2`
- `PurposeTemplateAnnotationDocumentUpdatedV2`

## 1.7.2

### Added

- Added optional `purposeTemplateId` to `PurposeV2`

## 1.7.1

### Added

- Added `signedContract` from `DelegationV2`
- Added `signedAt` from `DelegationContractDocumentV2`
- Added `signedContract` from `AgreementV2`
- Added `signedAt` from `AgreementDocumentV2`

## 1.7.0

### Added

- Added delegation events:
  - `DelegationContractGenerated`
  - `DelegationSignedContractGenerated`
- Added agreement events:
  - `AgreementContractGenerated`
  - `AgreementSignedContractGenerated`
- Added purpose events:
  - `RiskAnalysisDocumentGenerated`
  - `RiskAnalysisSignedDocumentGenerated`

## 1.6.9

- Removed `who` from `PurposeVersionStamp`

## 1.6.8

### Updated

- Renamed `EServicePersonalDataUpdatedAfterPublish` into `EServicePersonalDataFlagUpdatedAfterPublication`
- Renamed `EServicePersonalDataUpdatedByTemplateUpdate` into `EServicePersonalDataFlagUpdatedByTemplateUpdate`
- Renamed `EServiceTemplatePersonalDataUpdatedAfterPublish` into `EServiceTemplatePersonalDataFlagUpdatedAfterPublication`

## 1.6.7

### Added

- Added `personalData` in EServiceTemplate
- Added `EServiceTemplatePersonalDataUpdatedAfterPublish` eservice-template event
- Added `EServicePersonalDataUpdatedByTemplateUpdate` eservice event

## 1.6.6

### Added

- Added `personalData` in EService
- Added `EServicePersonalDataUpdatedAfterPublish` eservice event

## 1.6.5

### Added

- Added `PurposeVersionStamps`

## 1.6.4

### Added

- Added `EServiceSignalHubEnabled` and `EServiceSignalHubDisabled` eservice event

## 1.6.3

### Fixed

- Fixed deployment problem by deploying the correct version

## 1.6.2

### Updated

- Updated vitest from 2.0.4 to 2.1.9

## 1.6.1

### Updated

- Updated e-service data model removing `templateRef` in favor of `templateId`

## 1.6.0

### Added

- Added `EServiceDescriptorAgreementApprovalPolicyUpdated` eservice event

## 1.5.4

### Added

- Added `EServiceNameUpdatedByTemplateUpdate` eservice event

## 1.5.3

### Fixed

- Fixed missing `optional` keywords in `TemplateInstanceInterfaceMetadataV2` proto model properties

## 1.5.2

### Removed

- Removed `serverUrls` from `TemplateInstanceInterfaceMetadataV2`

## 1.5.1

### Fixed

- Fixed missing delegation export

## 1.5.0

### Added

- Added `EServiceTemplate` data models
- Added eservice-template events:
  - `EServiceTemplateAddedV2`
  - `EServiceTemplateDraftUpdatedV2`
  - `EServiceTemplateDraftVersionUpdatedV2`
  - `EServiceTemplateDraftVersionDeletedV2`
  - `EServiceTemplateDeletedV2`
  - `EServiceTemplateVersionInterfaceAddedV2`
  - `EServiceTemplateVersionDocumentAddedV2`
  - `EServiceTemplateVersionInterfaceDeletedV2`
  - `EServiceTemplateVersionDocumentDeletedV2`
  - `EServiceTemplateVersionInterfaceUpdatedV2`
  - `EServiceTemplateVersionDocumentUpdatedV2`
  - `EServiceTemplateVersionPublishedV2`
  - `EServiceTemplateNameUpdatedV2`
  - `EServiceTemplateIntendedTargetUpdatedV2`
  - `EServiceTemplateDescriptionUpdatedV2`
  - `EServiceTemplateVersionQuotasUpdatedV2`
  - `EServiceTemplateVersionAddedV2`
  - `EServiceTemplateVersionAttributesUpdatedV2`
  - `EServiceTemplateVersionSuspendedV2`
  - `EServiceTemplateVersionActivatedV2`
- Added eservice events:
  - `EServiceDescriptionUpdatedByTemplateUpdateV2`
  - `EServiceDescriptorQuotasUpdatedByTemplateUpdateV2`
  - `EServiceDescriptorAttributesUpdatedByTemplateUpdateV2`
  - `EServiceDescriptorDocumentAddedByTemplateUpdateV2`
  - `EServiceDescriptorDocumentUpdatedByTemplateUpdateV2`
  - `EServiceDescriptorDocumentDeletedByTemplateUpdateV2`

### Updated

- Updated `EServiceDescriptorV2` data model with optional `templateVersionRef` property
- Updated `EServiceV2` data model with optional `templateRef` property

## 1.4.2

### Updated

- Updated the structure of `delegationV2` message

## 1.4.1

### Changed

- Renamed `isDelegable` flag to `isConsumerDelegable`
- Renamed events `EServiceIsDelegableEnabledV2` and `EServiceIsDelegableDisabledV2` to `EServiceIsConsumerDelegableEnabledV2` and `EServiceIsConsumerDelegableDisabledV2`

## 1.4.0

### Added

- Added agreement events: `AgreementDeletedByRevokedDelegationV2` and `AgreementArchivedByRevokedDelegationV2`
- Added purpose evenets: `PurposeDeletedByRevokedDelegationV2` and `PurposeVersionArchivedByRevokedDelegationV2`

## 1.3.2

### Fixed

- Fix converter of EServiceNameUpdated

## 1.3.1

### Fixed

- Corrected release version

## 1.3.0

### Added

- Added delegation events: `ConsumerDelegationSubmittedV2`, `ConsumerDelegationApprovedV2`, `ConsumerDelegationRejectedV2` and `ConsumerDelegationRevokedV2`
- Added eservice events: `EServiceIsDelegableEnabledV2`, `EServiceIsDelegableDisabledV2`, `EServiceIsClientAccessDelegableEnabledV2` and `EServiceIsClientAccessDelegableDisabledV2`
- Added tenant events: `TenantDelegatedConsumerFeatureAddedV2` and `TenantDelegatedConsumerFeatureRemovedV2`
- Added `DelegatedConsumer` data model

### Changed

- Changed `TenantFeature` data model with new feature
- Changed `AgreementStamp` model with optional `delegationId`
- Changed `EService` model with new flags `isDelegable` and `isClientAccessDelegable`
- Changed `Purpose` model with optional `delegationId`and reserved position

## 1.2.0

### Added

- Added `Delegation` data models
- Added delegation events: `ProducerDelegationSubmittedV2`, `ProducerDelegationApprovedV2`, `ProducerDelegationRejectedV2` and `ProducerDelegationRevokedV2`
- Added eservice events: `EServiceDescriptorSubmittedByDelegateV2`, `EServiceDescriptorApprovedByDelegatorV2` and `EServiceDescriptorRejectedByDelegatorV2`
- Added `rejectionReasons` property in `EServiceDescriptorV2` data model

## 1.1.0

### Added

- Added eservice event `EServiceNameUpdated`
