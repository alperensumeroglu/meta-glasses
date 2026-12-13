# Photo workflow · XCTest results

[Back to project report](README.md)

**27 November 2026** · iOS 27.0.1 · arm64 · PracticeAnswersTests

**60 passed · 0 failed · 0 skipped.** Extracted from the saved Xcode result using xcresulttool. The test names match the 60 methods in the reviewed source. Only case names and outcomes are reproduced here. Device identifiers, raw diagnostics and captured media are excluded.

| Test case | Result |
| --- | --- |
| `testActualSetupFailuresDoNotTriggerARepeatedPermissionLoop()` | Passed |
| `testAdvancingPhotoTransferSurvivesOldThirtySecondDeadline()` | Passed |
| `testAnswerDeadlineCancelsSlowOperationAndWaitingNotices()` | Passed |
| `testBackgroundReconnectUsesOutputOnlyMixableAudio()` | Passed |
| `testCancellationAndInvalidResponsesAreNotRetried()` | Passed |
| `testCancellingAnInFlightAnswerStopsWaitingTicker()` | Passed |
| `testChoiceLettersUseUnambiguousTurkishCities()` | Passed |
| `testChoiceReadbackIncludesPrintedValueAfterTheSelectedCity()` | Passed |
| `testDeviceWarningsUseTypedEvidenceForBatteryHeatPowerAndUpdates()` | Passed |
| `testDoesNotSpeakMalformedOrUnsupportedAnswers()` | Passed |
| `testEmptyApprovedOutputIdentifierCannotEnableSpeech()` | Passed |
| `testExistingJourneyCanRecoverWhileConnectionSettingsAreVisible()` | Passed |
| `testFirstPhotoIsImmediatelyAvailableAndPhotosStayInCaptureOrder()` | Passed |
| `testForegroundReentryCanRestartAStoppedJourneyWithoutManualBegin()` | Passed |
| `testForegroundReentryDoesNotDuplicateAnActiveOrTransitioningSession()` | Passed |
| `testForegroundReentryNeverStartsPhotoModeOverVoiceOrSetupErrors()` | Passed |
| `testGenericSessionErrorsDoNotInventAHeatOrBatteryCause()` | Passed |
| `testGlassesDisconnectionOrMixedSpeakerOutputMutesSpeech()` | Passed |
| `testInvalidPhotoIsRejectedInsteadOfSilentlyWaiting()` | Passed |
| `testLegacyChoiceStillReadsItsCityAndReportsMissingOptionText()` | Passed |
| `testMalformedOptionTextDoesNotReachSpeech()` | Passed |
| `testManualStopPreventsAutomaticRestart()` | Passed |
| `testMathDecimalDivisionExponentAndSubtraction()` | Passed |
| `testMathIsSpokenWithTurkishOperatorsAndEnglishProseIsPreserved()` | Passed |
| `testMissingSpeechChannelsNeverFallBackToDefaultSpeaker()` | Passed |
| `testMixedQuestionsAreReadTrueFalseThenChoiceThenBlankThenWritten()` | Passed |
| `testNewGlassesConnectionPreparesPhotoModeWithoutAnExistingRetryIntent()` | Passed |
| `testNewGlassesConnectionRespectsVoiceModeAndSetupFailures()` | Passed |
| `testNewPhotoReplacesAllPreviouslyWaitingPhotos()` | Passed |
| `testNoQuestionsIsEmpty()` | Passed |
| `testPlaybackConfigurationIsAcceptedOnDevice()` | Passed |
| `testPreservesOriginalQuestionNumbers()` | Passed |
| `testPrintedOptionTextPreservesNumbersUnitsSignsAndOriginalLanguage()` | Passed |
| `testQueueIsBoundedAndStopClearsIt()` | Passed |
| `testRapidRequestReplacementCancelsAllOldWorkAndWaitingMessages()` | Passed |
| `testRecoveryBacksOffAndHasFiniteAttempts()` | Passed |
| `testRepeatedButtonFailuresEscalateWithoutAnEndlessSessionRestartLoop()` | Passed |
| `testReplacingACaptureDoesNotProduceAFalseFailureWarning()` | Passed |
| `testSecondTimeoutDoesNotRetryForever()` | Passed |
| `testSelectedGlassesOutputPermitsOnlyMatchingBluetoothRoute()` | Passed |
| `testSelectedUIDNeverAllowsSpeakerReceiverAirplayOrCarAudio()` | Passed |
| `testSimulatedHourOfRapidPhotosKeepsOnlyLatestPendingImage()` | Passed |
| `testSpeechChannelsMustBelongToTheSelectedGlasses()` | Passed |
| `testSpokenAuthenticationCauseDoesNotMislabelGenericServiceFailures()` | Passed |
| `testSpokenLabelsAnnounceOriginalQuestionNumbers()` | Passed |
| `testSpokenNetworkTimeoutAndInvalidResponseCausesStayDistinct()` | Passed |
| `testStalledTransferExpiresAndDuplicateProgressDoesNotExtendIt()` | Passed |
| `testStartingAnUnstableRecoveryDoesNotRestoreUnlimitedAttempts()` | Passed |
| `testTechnicalProseAndOptionLettersAreNotTranslated()` | Passed |
| `testTimeoutRetriesOnceWithConciseInstructionFlag()` | Passed |
| `testTransferHasAnAbsoluteBoundEvenWithProgress()` | Passed |
| `testTransfersStartedLateInSessionGetFreshTimeoutWindows()` | Passed |
| `testTransientCameraConnectionFailuresRemainEligibleForReconnect()` | Passed |
| `testUnknownOrPartialBodyDoesNotAnnounceSent()` | Passed |
| `testUnreadableOptionTextIsNotInventedOrSilentlySkipped()` | Passed |
| `testUnresolvedAndNonChoiceAnswersDoNotReadUnrelatedOptionText()` | Passed |
| `testUnselectedOutputNeverPermitsSpeechIncludingBluetooth()` | Passed |
| `testUploadNotificationWaitsForFullBodyAndFiresOnlyOnce()` | Passed |
| `testWaitingTickerRepeatsThenStopsWhenAnswerArrives()` | Passed |
| `testWaitingTickerStopsOnFailureAndCancellation()` | Passed |

## Recorded warnings

Xcode flagged multiple runtime warnings on two passing tests, `testBackgroundReconnectUsesOutputOnlyMixableAudio()` and `testPlaybackConfigurationIsAcceptedOnDevice()`. Their passing assertions do not resolve those warnings.
