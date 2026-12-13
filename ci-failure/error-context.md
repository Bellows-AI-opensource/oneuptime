# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: Postmortems.spec.ts >> an incident's Postmortem page >> a link in the postmortem: Edit Link sends it elsewhere, a bare domain made a web address, and Remove Link leaves its words
- Location: Postmortems/Postmortems.spec.ts:900:7

# Error details

```
Test timeout of 90000ms exceeded.
```

```
Error: locator.click: Test timeout of 90000ms exceeded.
Call log:
  - waiting for getByTestId('collaborative-editor-link-card').getByRole('button', { name: 'Remove Link' })
    - locator resolved to <button type="button" title="Remove Link" aria-label="Remove Link" data-testid="collaborative-editor-link-card-remove" class="inline-flex h-8 w-8 shrink-0 items-center justify-center rounded-md text-gray-600 transition-colors duration-150 focus:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 [@media(pointer:coarse)]:h-11 [@media(pointer:coarse)]:w-11 hover:bg-gray-100 hover:text-gray-900">…</button>
  - attempting click action
    2 × waiting for element to be visible, enabled and stable
      - element is not stable
    - retrying click action
    - waiting 20ms
    - waiting for element to be visible, enabled and stable
    - element is not stable
  - retrying click action
    - waiting 100ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - performing click action
    - <div tabindex="0" role="textbox" translate="no" aria-multiline="true" contenteditable="true" aria-label="Postmortem document" data-testid="collaborative-editor-content" class="tiptap ProseMirror collaborative-editor-content ProseMirror-focused">…</div> from <div id="root">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 100ms
    - waiting for element to be visible, enabled and stable
  - element was detached from the DOM, retrying

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - heading "Incident" [level=1] [ref=e8]
  - generic [ref=e10]:
    - navigation "Pages in this section" [ref=e11]:
      - generic [ref=e13]:
        - button "Collapse sidebar" [expanded] [ref=e15] [cursor=pointer]
        - generic [ref=e21]:
          - generic [ref=e22]:
            - button [expanded] [ref=e23] [cursor=pointer]:
              - heading "Overview" [level=6] [ref=e25]
            - generic [ref=e30]:
              - link "Overview" [ref=e31] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101
              - link "State Timeline" [ref=e38] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/state-timeline
              - link "SLA" [ref=e45] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/sla
          - generic [ref=e52]:
            - button [expanded] [ref=e53] [cursor=pointer]:
              - heading "Investigation" [level=6] [ref=e55]
            - generic [ref=e60]:
              - link "Description" [ref=e61] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/description
              - link "Root Cause" [ref=e68] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/root-cause
              - link "Remediation" [ref=e75] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/remediation
              - link "Runbooks" [ref=e83] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/runbooks
              - link "Postmortem" [ref=e90] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/postmortem
              - link "Linked Alerts" [ref=e98] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/alerts
          - generic [ref=e105]:
            - button [expanded] [ref=e106] [cursor=pointer]:
              - heading "Team" [level=6] [ref=e108]
            - generic [ref=e113]:
              - link "Roles" [ref=e114] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/roles
              - link "On-Call Executions" [ref=e121] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/on-call-policy-execution-logs
              - link "Owners" [ref=e128] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/owners
          - button [ref=e136] [cursor=pointer]:
            - heading "Notifications" [level=6] [ref=e138]
          - generic [ref=e142]:
            - button [expanded] [ref=e143] [cursor=pointer]:
              - heading "Notes" [level=6] [ref=e145]
            - generic [ref=e150]:
              - link "Private Notes" [ref=e151] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/internal-notes
              - link "Public Notes" [ref=e158] [cursor=pointer]:
                - /url: /dashboard/10000000-0000-4000-8000-0000000000a1/incidents/b0000000-0000-4000-8000-000000000101/public-notes
          - button [ref=e166] [cursor=pointer]:
            - heading "Developer" [level=6] [ref=e168]
          - button [ref=e173] [cursor=pointer]:
            - heading "Advanced" [level=6] [ref=e175]
    - generic [ref=e179]:
      - generic [ref=e186]:
        - generic [ref=e187]:
          - heading "Postmortem" [level=2] [ref=e189]
          - generic [ref=e190]:
            - status [ref=e193]:
              - generic [ref=e197]: Saved
            - button "Hide comments" [expanded] [ref=e200] [cursor=pointer]: "2"
            - button "Full Screen" [ref=e205] [cursor=pointer]
            - button "More postmortem options" [ref=e211] [cursor=pointer]
        - generic [ref=e216]:
          - generic [ref=e217]:
            - generic [ref=e218]:
              - generic [ref=e219]:
                - generic [ref=e220]: Status
                - 'button "Postmortem status: Draft. Change it." [ref=e225] [cursor=pointer]':
                  - generic [ref=e226]: Draft
              - generic [ref=e232]:
                - generic [ref=e233]: Owners
                - generic [ref=e236]:
                  - generic [ref=e237]:
                    - img "Alice Smith" [ref=e239]:
                      - generic [aria-hidden] [ref=e240]: AS
                    - img "Database Team" [ref=e242]:
                      - generic [aria-hidden] [ref=e244]: DT
                  - generic [ref=e249]: Alice Smith, Database Team
                  - button "Add owners" [ref=e251] [cursor=pointer]
            - generic [ref=e255]:
              - generic [ref=e256]:
                - term [ref=e257]: Severity
                - definition [ref=e258]:
                  - generic [ref=e259]: Critical
              - generic [ref=e262]:
                - term [ref=e263]: Started
                - definition [ref=e264]: Oct 20, 2026, 10:12 BST
              - generic [ref=e265]:
                - term [ref=e266]: Time to acknowledge
                - definition [ref=e267]: 4 minutes
              - generic [ref=e268]:
                - term [ref=e269]: Time to resolve
                - definition [ref=e270]: 23 minutes
          - generic [ref=e271]:
            - textbox "Postmortem document" [active] [ref=e275]:
              - heading "Summary" [level=2] [ref=e276]
              - paragraph [ref=e277]:
                - text: The primary Postgres node ran out of disk space at 09:12 UTC. Writes failed for 23 minutes, and the checkout API returned errors to about
                - strong [ref=e278]: 4% of customers
                - text: . The
                - link "runbook" [ref=e279]:
                  - /url: https://wiki.acme.test/postgres-disk
                - text: has the steps that brought it back.
              - heading "Timeline" [level=2] [ref=e280]
              - table [ref=e282]:
                - rowgroup [ref=e286]:
                  - row [ref=e287]:
                    - columnheader [ref=e288]:
                      - paragraph [ref=e289]: Time (UTC)
                    - columnheader [ref=e290]:
                      - paragraph [ref=e291]: What happened
                  - row [ref=e292]:
                    - cell [ref=e293]:
                      - paragraph [ref=e294]: 09:12
                    - cell [ref=e295]:
                      - paragraph [ref=e296]: The primary's disk filled up, and writes failed.
                  - row [ref=e297]:
                    - cell [ref=e298]:
                      - paragraph [ref=e299]: 09:16
                    - cell [ref=e300]:
                      - paragraph [ref=e301]: Alice Smith acknowledged the page.
                  - row [ref=e302]:
                    - cell [ref=e303]:
                      - paragraph [ref=e304]: 09:35
                    - cell [ref=e305]:
                      - paragraph [ref=e306]: Old WAL files were removed, and writes recovered.
              - heading "Root cause" [level=2] [ref=e307]
              - paragraph [ref=e308]: "WAL archiving had failed since the bucket's credentials were rotated, so WAL files piled up on the primary:"
              - paragraph [ref=e309]:
                - img "Disk usage on the primary, 08:00 to 10:00 UTC" [ref=e310]
              - code [ref=e312]: "LOG: archive command failed with exit code 1 DETAIL: The failed archive command was: wal-g wal-push /var/lib/postgresql/16/main/pg_wal/000000010000000A000000F3 --config /etc/wal-g/config.json"
              - blockquote [ref=e313]:
                - paragraph [ref=e314]: The 95% disk alert went to a channel nobody watches at night.
              - heading "Action items" [level=2] [ref=e315]
              - list [ref=e316]:
                - listitem [ref=e317]:
                  - generic [ref=e318]:
                    - checkbox "Task item checkbox for Alert at 80% disk usage instead of 95%." [checked] [ref=e319] [cursor=pointer]
                    - generic [ref=e320]: Task item checkbox for Alert at 80% disk usage instead of 95%.
                  - paragraph [ref=e322]: Alert at 80% disk usage instead of 95%.
                - listitem [ref=e323]:
                  - generic [ref=e324]:
                    - checkbox "Task item checkbox for Automate WAL archiving to object storage." [ref=e325] [cursor=pointer]
                    - generic [ref=e326]: Task item checkbox for Automate WAL archiving to object storage.
                  - paragraph [ref=e328]: Automate WAL archiving to object storage.
                - listitem [ref=e329]:
                  - generic [ref=e330]:
                    - checkbox "Task item checkbox for Page the on-call engineer, not a channel, for disk alerts." [ref=e331] [cursor=pointer]
                    - generic [ref=e332]: Task item checkbox for Page the on-call engineer, not a channel, for disk alerts.
                  - paragraph [ref=e334]: Page the on-call engineer, not a channel, for disk alerts.
            - region "Comments" [ref=e336]:
              - generic [ref=e337]:
                - heading "Comments 2 open threads" [level=3] [ref=e338]:
                  - text: Comments
                  - generic [ref=e339]: 2 open threads
                - generic [ref=e340]:
                  - button "Comment on the Postmortem" [ref=e341] [cursor=pointer]
                  - button "Hide comments" [ref=e345] [cursor=pointer]
              - list [ref=e349]:
                - listitem [ref=e350] [cursor=pointer]:
                  - button "ran out of disk space" [ref=e351]
                  - generic [ref=e352]:
                    - generic [ref=e353]:
                      - generic [aria-hidden] [ref=e354]: BJ
                      - generic [ref=e355]:
                        - generic [ref=e356]:
                          - generic [ref=e357]:
                            - generic [ref=e358]: Bob Jones
                            - generic "Oct 21, 2026, 11:02 BST" [ref=e359]: 2 months ago
                          - button "Resolve" [ref=e360]
                          - button "More actions" [ref=e365]
                        - paragraph [ref=e371]: Do we know why the 95% disk alert did not page anyone?
                    - generic [ref=e374]:
                      - generic [aria-hidden] [ref=e375]: AS
                      - generic [ref=e376]:
                        - generic [ref=e377]:
                          - generic [ref=e378]:
                            - generic [ref=e379]: Alice Smith
                            - generic "Oct 21, 2026, 11:09 BST" [ref=e380]: 2 months ago
                          - button "More actions" [ref=e382]
                        - paragraph [ref=e388]: "@Bob Jones it went to the old #db-alerts channel. I added an action item to move it."
                  - button "Reply" [ref=e390]
                - listitem [ref=e391]:
                  - generic [ref=e393]:
                    - generic [aria-hidden] [ref=e394]: BJ
                    - generic [ref=e395]:
                      - generic [ref=e396]:
                        - generic [ref=e397]:
                          - generic [ref=e398]: Bob Jones
                          - generic "Oct 21, 2026, 11:15 BST" [ref=e399]: 2 months ago
                        - button "Resolve" [ref=e400] [cursor=pointer]
                        - button "More actions" [ref=e405] [cursor=pointer]
                      - paragraph [ref=e411]: Can we add the disk usage graph from the hour before?
                  - button "Reply" [ref=e413] [cursor=pointer]
              - button [ref=e415] [cursor=pointer]
      - generic [ref=e421]:
        - generic [ref=e422]:
          - generic [ref=e423]:
            - heading "Publishing" [level=2] [ref=e424]
            - paragraph [ref=e425]: Show the postmortem on your status page, with the files that support it.
          - button [ref=e428] [cursor=pointer]
        - generic [ref=e434]:
          - generic [ref=e435]:
            - generic [ref=e436]: Postmortem Attachments
            - generic [ref=e439]: No postmortem attachments uploaded for this incident.
          - generic [ref=e443]:
            - generic [ref=e444]: Postmortem visible on Status Page?
            - generic [ref=e447]: "No"
      - generic [ref=e454]:
        - generic [ref=e456]:
          - heading "Action Items" [level=2] [ref=e457]
          - paragraph [ref=e458]: "What the team will do so this does not happen again: who owns each, and when it is due."
        - generic [ref=e460]:
          - generic [ref=e461]:
            - paragraph [ref=e462]: The postmortem lists 3 action items that are not tracked yet.
            - list [ref=e463]:
              - listitem [ref=e464]: Alert at 80% disk usage instead of 95%.
              - listitem [ref=e465]: Automate WAL archiving to object storage.
              - listitem [ref=e466]: Page the on-call engineer, not a channel, for disk alerts.
            - paragraph [ref=e467]: Each becomes an action item you can give an owner and a due date. Ticked boxes are tracked as done.
            - button [ref=e469] [cursor=pointer]
          - generic [ref=e473]:
            - generic [ref=e474]: New action item
            - textbox "New action item" [ref=e476]:
              - /placeholder: Add an action item, like Alert on connection pool usage
            - button [disabled] [ref=e477]
```

# Test source

```ts
  843  |     expect(page.context().pages()).toHaveLength(1);
  844  | 
  845  |     // The card hangs under the link, from where it starts.
  846  |     const [linkBox, cardBox] = await boxesInOneFrame([link, card]);
  847  |     expect(cardBox!.y).toBeGreaterThanOrEqual(linkBox!.y + linkBox!.height);
  848  |     expect(cardBox!.y).toBeLessThan(linkBox!.y + linkBox!.height + 24);
  849  |     expect(Math.abs(cardBox!.x - linkBox!.x)).toBeLessThan(12);
  850  |     await screenshot(page, "tab-link-card", false);
  851  | 
  852  |     // Its address opens the link in a new tab, and the card stays.
  853  |     await expectTheRunbookCutLoose(
  854  |       await opensOneTab(page, async () => {
  855  |         await address.click();
  856  |       }),
  857  |     );
  858  |     await expect(card).toBeVisible();
  859  | 
  860  |     // Escape puts the card away, the caret still in the link.
  861  |     await page.keyboard.press("Escape");
  862  |     await expect(card).toHaveCount(0);
  863  | 
  864  |     // With the caret in other words, Ctrl+click opens the link at once, and the caret stays there.
  865  |     await editor(page).getByRole("heading", { name: "Root cause" }).click();
  866  |     await expect(card).toHaveCount(0);
  867  |     await expectTheRunbookCutLoose(
  868  |       await opensOneTab(page, async () => {
  869  |         await link.click({ modifiers: ["ControlOrMeta"] });
  870  |       }),
  871  |     );
  872  |     await expect(card).toHaveCount(0);
  873  |     await expect(page.getByTestId("collaborative-editor-toolbar")).toHaveCount(
  874  |       0,
  875  |     );
  876  | 
  877  |     // A middle click, as on any link.
  878  |     await expectTheRunbookCutLoose(
  879  |       await opensOneTab(page, async () => {
  880  |         await link.click({ button: "middle" });
  881  |       }),
  882  |     );
  883  |     await expect(card).toHaveCount(0);
  884  | 
  885  |     // Alt+Enter, with the caret in the link.
  886  |     await link.click();
  887  |     await expect(card).toBeVisible();
  888  |     await expectTheRunbookCutLoose(
  889  |       await opensOneTab(page, async () => {
  890  |         await page.keyboard.press("Alt+Enter");
  891  |       }),
  892  |     );
  893  | 
  894  |     // Nothing was typed into the postmortem on the way, and one tab opened each time.
  895  |     await expect(page.getByTestId("document-save-status")).toHaveText(/Saved/);
  896  |     expect(await serverMarkdown(page)).toBe(written);
  897  |     expect(page.context().pages()).toHaveLength(1);
  898  |   });
  899  | 
  900  |   test("a link in the postmortem: Edit Link sends it elsewhere, a bare domain made a web address, and Remove Link leaves its words", async ({
  901  |     page,
  902  |   }: {
  903  |     page: Page;
  904  |   }) => {
  905  |     await openTab(page, "&incident=1&note=rich");
  906  |     await expect(editor(page)).toContainText("ran out of disk space");
  907  | 
  908  |     const card: Locator = page.getByTestId("collaborative-editor-link-card");
  909  | 
  910  |     await editor(page).locator("a", { hasText: "runbook" }).click();
  911  |     await card.getByRole("button", { name: "Edit Link" }).click();
  912  | 
  913  |     const field: Locator = page.getByTestId(
  914  |       "collaborative-editor-link-address",
  915  |     );
  916  |     await expect(field).toHaveValue(RUNBOOK);
  917  | 
  918  |     // javascript: is refused, with why under the field.
  919  |     await field.fill("javascript:alert(document.cookie)");
  920  |     await page.getByTestId("collaborative-editor-apply-link").click();
  921  |     await expect(
  922  |       page
  923  |         .getByTestId("collaborative-editor-selection-menu")
  924  |         .getByRole("alert"),
  925  |     ).toHaveText("Enter a valid URL.");
  926  |     await expect(field).toBeVisible();
  927  | 
  928  |     await field.fill("wiki.acme.test/postgres-disk");
  929  |     await field.press("Enter");
  930  | 
  931  |     await expect(
  932  |       editor(page).locator("a", { hasText: "runbook" }),
  933  |     ).toHaveAttribute("href", "https://wiki.acme.test/postgres-disk");
  934  |     await expect
  935  |       .poll(async (): Promise<string> => {
  936  |         return await serverMarkdown(page);
  937  |       })
  938  |       .toContain("[runbook](https://wiki.acme.test/postgres-disk)");
  939  | 
  940  |     // Remove Link: the words stay, as words.
  941  |     await editor(page).getByRole("heading", { name: "Root cause" }).click();
  942  |     await editor(page).locator("a", { hasText: "runbook" }).click();
> 943  |     await card.getByRole("button", { name: "Remove Link" }).click();
       |                                                             ^ Error: locator.click: Test timeout of 90000ms exceeded.
  944  | 
  945  |     await expect(editor(page).locator("a", { hasText: "runbook" })).toHaveCount(
  946  |       0,
  947  |     );
  948  |     await expect(editor(page)).toContainText("The runbook has the steps");
  949  |     await expect
  950  |       .poll(async (): Promise<string> => {
  951  |         return await serverMarkdown(page);
  952  |       })
  953  |       .toContain("The runbook has the steps");
  954  |   });
  955  | 
  956  |   test("a viewer opens a link in the postmortem with a click, in a new tab, with no card", async ({
  957  |     page,
  958  |   }: {
  959  |     page: Page;
  960  |   }) => {
  961  |     await standInForTheRunbook(page);
  962  |     await openTab(page, "&incident=1&note=rich&role=viewer");
  963  |     await expect(editor(page)).toContainText("ran out of disk space");
  964  |     await expect(editor(page)).toHaveAttribute("contenteditable", "false");
  965  | 
  966  |     await expectTheRunbookCutLoose(
  967  |       await opensOneTab(page, async () => {
  968  |         await editor(page).locator("a", { hasText: "runbook" }).click();
  969  |       }),
  970  |     );
  971  |     await expect(
  972  |       page.getByTestId("collaborative-editor-link-card"),
  973  |     ).toHaveCount(0);
  974  |   });
  975  | 
  976  |   test("@ in the postmortem lists the project's people; / lists the blocks, the incident's timeline first", async ({
  977  |     page,
  978  |   }: {
  979  |     page: Page;
  980  |   }) => {
  981  |     await openWritten(page);
  982  | 
  983  |     await editor(page)
  984  |       .getByText(/Automate WAL archiving/)
  985  |       .click();
  986  |     await page.keyboard.press("End");
  987  |     await page.keyboard.type(" Owner: @Bo");
  988  | 
  989  |     const people: Locator = page.getByRole("listbox", {
  990  |       name: "People to mention",
  991  |     });
  992  |     await expect(people).toBeVisible();
  993  |     await expect(
  994  |       people.getByRole("option", { name: /Bob Jones/ }),
  995  |     ).toBeVisible();
  996  |     await screenshot(page, "tab-mention", false);
  997  | 
  998  |     await people.getByRole("option", { name: /Bob Jones/ }).click();
  999  |     await expect(
  1000 |       editor(page).locator(".collaborative-editor-mention").first(),
  1001 |     ).toContainText("Bob Jones");
  1002 | 
  1003 |     await page.keyboard.press("Enter");
  1004 |     await page.keyboard.type("/");
  1005 | 
  1006 |     const blocks: Locator = page.getByRole("listbox", { name: "Blocks" });
  1007 |     await expect(blocks).toBeVisible();
  1008 |     await expect(blocks.getByRole("option").first()).toContainText(
  1009 |       "Incident Timeline",
  1010 |     );
  1011 |     await screenshot(page, "tab-slash-menu", false);
  1012 | 
  1013 |     // The incident's timeline, as a table: its state changes and notes, oldest first.
  1014 |     await page.keyboard.press("Enter");
  1015 |     await expect(editor(page).locator("table")).toContainText(
  1016 |       "Moved to Acknowledged",
  1017 |     );
  1018 |     await expect
  1019 |       .poll(async (): Promise<string> => {
  1020 |         return await serverMarkdown(page);
  1021 |       })
  1022 |       .toContain("Private note: Paged the database on-call");
  1023 |   });
  1024 | 
  1025 |   test("Version History: every version, what changed since, and Restore", async ({
  1026 |     page,
  1027 |   }: {
  1028 |     page: Page;
  1029 |   }) => {
  1030 |     await openWritten(page);
  1031 | 
  1032 |     await page.getByRole("button", { name: "More postmortem options" }).click();
  1033 |     await page.getByRole("menuitem", { name: "Version History" }).click();
  1034 | 
  1035 |     const history: Locator = page.getByTestId("postmortem-history");
  1036 |     await expect(history.getByTestId("postmortem-version")).toHaveCount(3);
  1037 |     await expect(
  1038 |       history.getByTestId("postmortem-version").first(),
  1039 |     ).toContainText("Shared with the customer");
  1040 |     await expect(history.getByTestId("postmortem-version-counts")).toHaveText(
  1041 |       "1 line added1 line removed",
  1042 |     );
  1043 |     await screenshot(page, "tab-history", false);
```