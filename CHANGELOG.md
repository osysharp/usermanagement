# Osysharp.UserManagement — changes

## Next
- Two API keys issued at the same moment for one account no longer land in one slot, where the first was dead although it was
  handed out: each takes its own slot, and one there is no slot for is refused with "This account already holds two keys".
  A second revoke of a key already revoked no longer empties the slot a newer key was just given. No call changes; nothing migrates.

## 1.6.0
- `ApiKey.IssueAsActor(person, name, reason?, tools?, expiresIn?)`: `ApiKey.Issue` run by the app's own actor that the new
  policy `IssuesPlainApiKeys` names, recorded in the actor's name. The key is answered once to the calling code; a retained
  trace holds it masked and the log sink masks its shape, and only its hash and last four characters are kept, as with `Issue`.
- That actor may also revoke a key it issued itself (`key.Revoke(…)`) and add an integration with no organisation
  (`Integration.Register(…)`), answered for by a person as every integration is. It issues keys ONLY to an integration it
  added itself (an add its run applied; one refused admits nothing, whatever it named): a key for a person, or for anybody
  else's integration, is refused, sealed or plain, because the code that holds it could act as them. The app bounds which role such an integration holds, with a deny of its own on `AccessChange`.
- Opt-in: `IssuesPlainApiKeys` is false until the app names its actor. An actor named only by `IssuesApiKeys` (keys sealed
  for a host) gains nothing: `Issue`, `IssueSealedForAsActor` and every rule a people manager meets are unchanged. Nothing
  migrates.

## 1.0.0
- Code is grouped where a reader looks for it: every change to somebody's access is made through `AccessChange`
  (`AccessChange.GrantRole(…)`, `AccessChange.Deactivate(…)`, `AccessChange.Record(…)`, `AccessChange.Trail(…)`, a change's
  own `change.Describe()`), API keys through `ApiKey` (`ApiKey.Issue(…)`, `key.Revoke(…)`, `ApiKey.Issued`), integrations through
  `Integration` (`Integration.Register(…)`, `integration.Reassign(…)`), and the people list through `PeopleDirectory`
  (`PeopleDirectory.Rows(…)`). Names say what they do without a query verb (`AddIntegration` → `Integration.Register`,
  `AddToOrganization` → `AccessChange.EnrolInOrganization`, `RemoveFromOrganization` → `AccessChange.TakeOutOfOrganization`).
- `ThrowIfRefused`, the 0.13 name kept for old code, is removed.
- No longer public, the package's own: `AccessProblem(…)`, `Ago(…)`, `ApiKeyProblem(…)`, `AppRuleRefusal(…)`, `ApplyKeyIssued(…)`, `EndPresenceAfter(…)`, `ExpireOnTheHour(…)`, `ExpireStaleAccessChanges(…)`, `ExpiredRefusal(…)`, `IssueSealed(…)`, `MakeIntegration(…)`, `NewIntegrationAddress(…)`, `NotListed(…)`, `OrganizationRolesOf(…)`, `PeopleGrantsOf(…)`, `PeopleMembershipsOf(…)`, `PersonInitials(…)`, `ReassignProblem(…)`, `RecordCellsOf(…)`, `RecordKeyChange(…)`, `RoleTone(…)`, `RolesOf(…)`, `TakeEveryKeyOff(…)`, `TakeKeyOff(…)`, `TellExpired(…)`, `ThrowUnlessApplied(…)`, `WaitedTooLong(…)`, `RecordAccessChange(…)` (now the internal `AccessChange.Record`), `ApplyAccessChange(…)` (now the internal `AccessChange.Apply`), `Everybody(…)` (the 0.7.0 two-argument form is removed), `NameOf(…)`, the mail component `AccessChangeExpiredMail`.
- Grouped into classes (`osy restructure`). Calls move:
  - `AccessChangeClockSkewAtMost()` → `AccessChange.ClockSkewAtMost()`
  - `AccessChangeWaitsAtMost()` → `AccessChange.WaitsAtMost()`
  - `AccessEvent` → `AccessChange.TrailEvent` (a class)
  - `AccessTrail(…)` → `AccessChange.Trail(…)`
  - `AccessTrailMost()` → `AccessChange.TrailMost()`
  - `AddIntegration(…)` → `Integration.Register(…)`
  - `AddToOrganization(…)` → `AccessChange.EnrolInOrganization(…)`
  - `AddressChangeAct(…)` → `AccessChange.AddressChangeAct(…)`
  - `ApiKeyLine` → `ApiKey.Line` (a class)
  - `ApiKeyLines(…)` → `ApiKey.Lines(…)`
  - `ChangeAddress(…)` → `AccessChange.ChangeAddress(…)`
  - `Deactivate(…)` → `AccessChange.Deactivate(…)`
  - `Describe(c)` → `c.Describe()`
  - `GrantInOrganization(…)` → `AccessChange.GrantInOrganization(…)`
  - `GrantRole(…)` → `AccessChange.GrantRole(…)`
  - `IntegrationLines(…)` → `Integration.Lines(…)`
  - `IssueApiKey(…)` → `ApiKey.Issue(…)`
  - `IssueApiKeySealedFor(…)` → `ApiKey.IssueSealedFor(…)`
  - `IssueApiKeySealedForAsActor(…)` → `ApiKey.IssueSealedForAsActor(…)`
  - `IssuedApiKey` → `ApiKey.Issued` (a class)
  - `IssuedSealedApiKey` → `ApiKey.IssuedSealed` (a class)
  - `KeyHolders()` → `Integration.KeyHolders()`
  - `KeyToolSets()` → `ApiKey.ToolSets()`
  - `MayInvitePeople()` → `PeopleDirectory.MayInvitePeople()`
  - `PeopleList(…)` → `PeopleDirectory.Rows(…)`
  - `PeopleShown()` → `PeopleDirectory.PeopleShown()`
  - `PersonDetailOf(…)` → `PeopleDirectory.PersonDetailOf(…)`
  - `Reactivate(…)` → `AccessChange.Reactivate(…)`
  - `ReassignIntegration(integration, …)` → `integration.Reassign(…)`
  - `RemoveFromOrganization(…)` → `AccessChange.TakeOutOfOrganization(…)`
  - `ResetSecondFactor(…)` → `AccessChange.ResetSecondFactor(…)`
  - `RevokeApiKey(key, …)` → `key.Revoke(…)`
  - `RevokeInOrganization(…)` → `AccessChange.RevokeInOrganization(…)`
  - `RevokeRole(…)` → `AccessChange.RevokeRole(…)`
  - `SignOutEverywhere(…)` → `AccessChange.SignOutEverywhere(…)`
  - `SignedInWhen(…)` → `PeopleDirectory.SignedInWhen(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.UserManagement@1;`, then the calls above.

## 0.19.0
- `IssueApiKeySealedFor(person, name, to:, kind:, why:, reason:, tools:, expiresIn:)`: a people manager issues a key SEALED
  (fcs1) for a host row whose entity declares `[SealRecipient]` (`to:` is an `Entity`), through
  `Security.NewApiKeySealedFor` — so the key is never shown to anybody, this code included. The same `ApiKeyIssued` access
  change, run and applied in the same commit, the same two key slots and refusals as `IssueApiKey`; it answers
  `IssuedSealedApiKey { Id, Sealed }`, sealed under the fcs1 `name` = the key record's id.
- `IssueApiKeySealedForAsActor(…)`: the same, run by one of the app's own actors the app lets issue keys —
  `[Extensible] virtual policy IssuesApiKeys => false;`, granted per actor
  (`policy IssuesApiKeys => user == Actor.Of<ReviewKeys>();`). Such an actor may create an `ApiKey`
  and an `ApiKeyIssued` access change in its own name, and reads only those.
- `expiresIn:` (a `TimeSpan`) on `IssueApiKey` and both new functions: a key that stops working that long after it is
  issued (401 on the tool server and the REST API from then on). `ApiKey.ExpiresAt` (appended) keeps when.
- Needs osy 0.25.0.

## 0.18.0
- `ChangeAddress(person, newAddress, reason, presence)`: a people manager moves somebody's sign-in address, recorded as an
  access change (`AccessChangeKind.AddressChanged`, appended; `AccessChange.OldAddress`, `NewAddress`, `OldAddressProven`)
  and made by Osysharp.UserAccounts' `AskAddressFor`, which trusts the new address only once it is proven. A reason is
  required, a manager never moves their own address here, and the change is recorded only through the function
  (`deny create where Kind == AddressChanged except via ChangeAddress`), after the manager's presence for that person and
  that address (`AddressChangeAct`) is taken.
- `PeopleSetup.Presence` (`PeoplePresence`): how a manager shows they are present for such a change — the UserAccounts
  kit's presence proof by default (`StartPresence`/`ProvePresence`, taken once); derive and override `Require` to ask it
  another way (Admin asks a factor that has settled for 72 hours).
- Needs Osysharp.UserAccounts 2.2.0.

## 0.15.0
- The hourly sweep reaches a change that has NO run (one recorded before `AccessChangeFlow` was deployed): the workflow names
  who may start it by hand, `StartedBy = u => u == Actor.Of<AccessChanger>()`. With the default door ("may change the row")
  the sweep's `StartAgain` was refused for such a change, which then waited for ever.
- A change to somebody's access is made when it is asked for, or not at all: one its run did not apply within 24 hours
  (`AccessChangeWaitsAtMost()`) is expired — the new state `AccessChangeState.Expired`, appended after `Refused` — with the
  reason, and never made. Its run checks the age first, before anything else, and an hourly sweep (`AccessChangeExpiry`, on
  the one `AccessChangeSweep` row the app's start hook makes) starts the run again of every change still waiting after its
  day, so a change whose run failed or ended is expired too. The manager who asked is mailed (`AccessChangeExpiredMail`);
  the trail marks it "Expired" (`AccessEvent.Expired`), and a function that recorded it says why it was not made.
- `AccessChange.At` is a `[CreatedAt]` stamp, written by the platform when the change is recorded: a change's age is not
  the caller's to set. Rows recorded before keep the time they were given — and one that says it was asked for more than
  five minutes ahead of the clock (`AccessChangeClockSkewAtMost()`) is expired as one that waited too long.
- The `AccessChangeSweep` row is made by the start hook as `AccessChanger` (`[OnStart(RunsAs = AccessChanger)]`); a people
  manager no longer may create one.

## 0.13.0
- The People list (and who a key can be issued to) leaves out every declared actor's account — a workflow's run, an agent,
  this kit's `AccessChanger`, Invitations' `InvitationRun`, the app's own robots — whatever the directory's `Listed`/`Hidden`
  say. Which accounts are actors is the platform's catalogue (`Actor.PrincipalIds()`), never an address. 0.12.0 listed
  them as people.
- The People page's head is a band across the whole area (the page-head tokens' ground and rule), its words in the page's own
  measure; the list below keeps `Length.PeoplePageW` (no longer a hard-coded 1120px — the token is the theme's to set). The
  API keys and Access changes pages draw their `SettingsPage` head as the same band.
- A table's title on the API keys page is sized by `FontSize.PageSectionTitle`, so a shell with a small page title sets its sections' headings smaller.
- Needs Osysharp.Ui 3.5.0.
