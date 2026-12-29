# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.1] - 2026-12-29
### Changed
- Updated transitive dependencies `vite`, `hono` and `semver` to address npm security advisories.
- The CrowdSec cluster installation option is now labeled `LAPI only in master node`.
- The installed policy comparison option is now labeled `Compare with installed`.
- Updated npm packages to the latest versions.

### Fixed
- The policy operation log confirmation timeout now resets when progress messages arrive after the API response.
- User creation and password reset forms now show and enforce the API password requirements.
- CrowdSec cluster installation retains retry and cancellation controls after master preparation, connectivity, or partial installation failures.
- Cancelling an incomplete CrowdSec installation confirms the cleanup, reports failures, and avoids marking the plugin as successfully installed.


## [3.0.0] - 2026-12-14
### Added
- CI workflows for SonarQube code analysis, Trivy dependency vulnerability scanning, and Gitleaks secret scanning.
- CrowdSec management interface for firewalls and clusters, including installation, status, Console enrollment, collections, decisions, alerts, Machines, Bouncers, and service actions.
- CrowdSec Local API and Machine modes, including cluster role transitions and manually configured external Local APIs.
- CrowdSec Firewall Bouncer blocking statistics and collection acquisition log-path management.
- Reusable plugin parameter dialogs, used by CrowdSec and Suricata.
- FWCloud exports show a confirmation explaining which credentials are omitted and which need to be reconfigured after import.
- The compilation log offers a comparison with the installed policy, including node selection for clusters.
- Read-only user role with assigned FWCloud access, available when creating or editing users, and a visible read-only access indicator.
- Read-only restrictions across policy, object, interface and VPN editors and context menus, preserving supported viewing and navigation actions while disabling editing, compilation, installation and configuration changes.
- Audit log event category filter (compilation, installation, creation, modification, deletion, login, logout and other) with multiple selection; entries without a category are shown as Unclassified.
- Audit logs now show authentication outcomes and identify unauthenticated login and logout events.
- Audit log calendar-day and custom date/time range filters in the browser's local timezone, sent to the API as inclusive UTC boundaries.
- Audit log FWCloud, firewall and cluster filters accept a name, a numeric ID or `Name (ID)`, keeping history available after renaming or deletion.
- Audit log outcome filter and resource history links, hidden unless `auditLogStructuredSearch` is enabled in `assets/config/config.json`.
- Server-side sorting of the audit log table by start and end timestamps.
- Default-enabled audit log filter to hide confirmation token requests, remembered with the other filters.
- OpenVPN, WireGuard and IPsec server context menus now offer a **Show clients list** action that displays the clients' certificate common names and configured IPs, with a CSV download in the dialog.
- Firewall and cluster menus provide policy script history, script content and comparisons, including a comparison of the current compiled policy with the installed policy on a selected node.
- Policy script backup retention settings and cleanup are available for firewalls and clusters; cleanup runs after successful installations.
- Cluster policy installation supports selecting the node order, checking connections and displaying per-node installation and recovery results.
- FWCloud imports show a warning when encrypted credentials could not be migrated. The dialog lists affected resources with their IDs in parentheses, identifies regenerated WireGuard keys, and lets users open the imported FWCloud directly.

### Changed
- Policy grid rendering now uses variable-height virtualization for improved performance on large rule sets.
- Updated Angular framework and CLI patch releases, transitive security overrides, and explicit Markdown and zone runtime dependencies to resolve known npm vulnerabilities.
- Updated the `beasties` override and its dependencies to address npm security advisories.
- Only administrators can manually take control of a locked FWCloud. For managers, FWClouds are locked automatically when opened and unlocked when leaving. Read-only users can view FWClouds without locking them.
- The audit log category selector shows the selected categories as chips, stays readable across themes, has no search box and labels its select-all checkbox as "All".
- OpenVPN history supports local and UTC date display and filters based on exact instants.
- Updated transitive dependencies to address npm security advisories.

### Fixed
- Plugin installation messages now resolve localized plugin names correctly, including identifiers with hyphens.
- Firewall access credential dialog fields no longer cause horizontal scrolling.
- DNS object name fields now use the correct Hostname label.
- WireGuard configurations can be opened even when keys are missing.
- Policy history closes on errors and reports missing Agent or SSH connection settings.
- Cluster policy status indicators preserve pending installation state across node updates.
- CrowdSec Bouncer success messages retain their content in cluster installation logs.
- FWCloud lock handling now ignores stale responses after switching clouds and serializes lock requests to prevent acquisition and release races.
- The FWCloud selector and its dropdown in the user form now have opaque backgrounds for readability.
- Audit log JSON export downloads every entry matching the active filters in a single file, fetched in batches with progress, cancellation and consistency checks.
- Audit log date and time filters use the 24-hour format, keep invalid typed times visible without broadening the query, and preserve the selected seconds and milliseconds.
- Copying and pasting several filter or NAT policy rules keeps the order in which they appear in the policy, whatever the order in which they were selected. In every policy grid, Ctrl+V and Ctrl+Shift+V now paste below the last and above the first selected rule in the policy instead of the last and first rule clicked.
- Policy installation, recovery and backup cleanup logs show the correct node state and report when recovery or cleanup is unavailable.
- VPN client block state is updated after API confirmation.


## [2.5.6] - 2026-08-26
### Changed
- Policy grid rendering was optimized for large rule sets using virtualization with variable row heights, improving scrolling performance while preserving navigation, grouping, resizing, and drag-and-drop behavior.

### Fixed
- DNS object name fields now use the correct “Hostname” label instead of “DNS server”.


## [2.5.5] - 2026-08-19
### Added
- OpenVPN server status sampling configuration controls, including activation, validation, request handling, and tree status indicators.
- Suricata cluster installation now provides a single interface selector populated with all cluster interfaces, and supports selecting nodes when applying the Proofpoint ET license code.

### Changed
- Resolved all known npm dependency vulnerabilities by updating the Angular framework and CLI packages, Tailwind CSS, PostCSS, and other build-tooling dependencies to their latest patched versions.
- Added a `less` override so the build tooling no longer pulls the unmaintained `image-size` transitive dependency, clearing the remaining high severity audit advisories.
- Replaced the deprecated `@angular/animations` triggers with native `animate.enter` and `animate.leave` CSS animations, and removed the package from the dependencies.
- Removed the deprecated `@angular/platform-browser-dynamic` package, initializing the testing environment through `@angular/platform-browser/testing` instead.
- OpenVPN status sampling now normalizes the status file path separately from its dump interval.

### Fixed
- OpenVPN client 2FA state is now reset when cloning a client configuration.
- Removed a debug console log from the OpenVPN status sampling check.
- OpenVPN server configuration only accepts supported `status-version` values when saving.
- OpenVPN status view now parses connected clients and routing records from status format versions 1, 2 and 3.
- Fail2Ban compatibility rules now show an informative message.


## [2.5.4] - 2026-07-08
### Added
- Optimized NFTables policy compilation can now be configured from the firewall and cluster panels.
- OpenVPN status sampling activation was added to the VPN UI.
- OpenVPN client 2FA state is now shown in VPN trees.
- OpenVPN client 2FA activation now supports the shared 2FA panel, secret copy and visibility controls, QR dialog refinements, and downloading the updated client configuration.
- OpenVPN connection history table pagination.
- Policy tree scroll position persistence per FWCloud, view, and tree, restored together with the active policy selection.
- Suricata plugin activation parameters dialog, including interface labels and OINKCODE validation.

### Changed
- Angular and related build tooling dependencies were updated, with refreshed security overrides.
- Translation files are now loaded through a local multi-resource HTTP loader instead of the external `ngx-translate-multi-http-loader` package.
- OpenVPN server configuration now exposes and manages status sampling state, including the `status-version` default option.
- OpenVPN server installation defaults and systemctl unit selection now use the server installation directory.
- Tree expansion persistence and node type handling were optimized.
- OpenVPN 2FA activation and deactivation progress logs were simplified.

### Fixed
- Policy object info tooltips now keep a stable position and avoid flickering when hovering over policy grid objects.
- Removed the forced Vite override so Angular can use its supported optimizer version without deprecated Vite optimizer warnings.
- OpenVPN history date filtering, local timestamp display, empty chart data, grouped row alignment, and date input behavior were corrected.
- Duplicate force unlock requests are now prevented.
- Backup and restore tab button styles were simplified.
- The firewall tree root now expands correctly on the first FWCloud visit and persists the initial expansion state.
- Systemctl action icons and command logging were refined in the OpenVPN panel.


## [2.5.3] - 2026-05-21
### Fixed
- Update dialog loader no longer remains visible over the available versions panel after checking for updates.


## [2.5.1] - 2026-05-20
### Fixed
- Help panel version labels no longer show the context-menu cursor icon, and the license link now appears on its own line.


## [2.5.0] - 2026-05-19
### Added
- Optimized IPTables compilation option in firewall and cluster configuration panels.
- Audit log request duration display, start/end time columns, HTTP status column, and compact status badges.
- Audit logs `+Info` action to open a lazy detail viewer with masked structured payload display, safe header filtering, JSON section copy actions, and responsive compact entries.
- OpenVPN server 2FA now adds `auth-gen-token` as a regular editable option that can be edited or deleted from option grids.

### Changed
- Updated npm packages to the latest versions.
- Audit log filters now use the API `started_at_from`, `started_at_to`, and `source_ip` parameters, and timestamps are handled as UTC values without local offset adjustment.
- Audit log table sizing, column balance, info actions, long-value wrapping, and detail dialog scrolling were improved for large payloads and smaller viewports.
- Realtime socket handling now supports explicit reconnect attempts, channel-scoped message subscriptions, and cleaner listener cleanup across compile/install and VPN operations.
- IPTables save operations now clean up subscriptions, timers, and active API calls more reliably during completion, cancellation, timeout, and component destruction.

### Fixed
- Policy grid action and Apply To dropdown overlays are no longer clipped inside the table.
- Where-used navigation now opens the target policy and scrolls directly to the referenced rule, including virtual-scroll policy tables.
- Firewall dialogs now initialize the requested tab before opening.
- WebSocket reconnection and channel cleanup were hardened to avoid stale subscriptions and missed connection recovery.


## [2.4.2] - 2026-04-29
### Changed
- Refined changelog dialog presentation, including markdown styling and header/action icon spacing.
- Updated clickable-area and context menu alignment styles to improve responsiveness.
- Simplified the rule color picker dialog and interface editor styling, and increased object panel label size and spacing for readability.
- Optimized VPN traffic byte-formatting helpers and reused them across status charts.
- OpenVPN 2FA install/uninstall operations in clusters now follow the same process structure used by other plugins, with clearer phase separation and high-level progress messages per step.
- OpenVPN 2FA cluster UI readability was improved by adding visual separation between firewall groups in the left table and between the table and the log panel.

### Fixed
- OpenVPN 2FA integrated logs no longer indent task messages unexpectedly.
- OpenVPN 2FA agent script output markers (`ENABLED`/`DISABLED`) are no longer displayed in the UI log.
- OpenVPN client remote handling now allows removing entries until one remains, while preventing deletion of the last required remote.
- OpenVPN client/server deletion now also removes 2FA configuration from firewalls, preventing reinstall conflicts when recreating entities with the same name.
- Remote option readonly handling now applies only under the correct conditions in OpenVPN configuration.
- Interface editor scrolling now stays contained inside cards.
- Lock status toast behavior now clears immediately when requested and handles messages consistently.
- VPN status totals now format traffic values with suitable units to prevent overflow.
- Restored changelog action icon visibility when closing the docs dialog.


## [2.4.1] - 2026-04-22
### Added
- Update availability checks in the FWCloud selector, with direct handling of the update panel dialog.
- Global loading spinner for policy table reloads in the Policy section.

### Changed
- Tree selection persistence now relies only on stable numeric node IDs, removing obsolete cache metadata and improving restore performance when switching between Policy and VPN sections.
- Tree rebuild state handling was optimized to hydrate cached expansion state more efficiently and prune stale nodes while preserving collapsed branches.
- Firewall tree icon warm-up was refined and FontAwesome was upgraded to version 7.
- Unused loading indicators were removed from Policy and Dashboard components.

### Fixed
- Tree expansion state after searches, so temporary search matches no longer leave unrelated nodes expanded.
- Duplicate policy restore requests while keeping tree selection synchronized across section switches.
- Policy tree filtering so results are applied immediately while typing.
- Global loading state refresh reliability for the application BlockUI spinner.
- Console warnings caused by the unused SVG preload link in `index.html`.


## [2.4.0] - 2026-04-14
### Added
- OpenVPN two-factor authentication (2FA) support in the UI for server and client configurations, including checks, confirmation dialogs, status messages, QR code display for client enrollment, and immutable script-based 2FA options.
- FWCloud Audit Logs menu entry with prefilled FWCloud, firewall, and cluster context filters.
- Audit log quick filters persistence in local storage, plus support for entity IDs and ID-based filtering in the logs view.
- Dedicated configuration tab for audit log archive settings.
- Node.js version control in the updates UI, including blocked update notifications when the runtime is incompatible.

### Changed
- Angular, NgRx, PrimeNG, TypeScript, and related package dependencies upgraded and aligned to current versions; package versions were also standardized in `package.json`.
- Audit log filtering behavior refined to rely on server-side filtering, normalize local-time date handling, and prefill recent post-install views from the last installation timestamp.
- PrimeNG 21 styling and BlockUI behavior aligned across the FWCloud selector, dashboard, cloud edit, policy, and compile/install panels.
- Policy table rendering improved with dynamic scroll height, virtual scrolling, and better viewport handling.
- OpenVPN status panel layout and toolbar alignment adjusted for more consistent charts and totals display.
- IPSec configuration panels improved to support clients without associated servers and to validate associated IP objects more clearly.


## [2.3.2] - 2026-02-12
### Fixed
- OpenVPN logs history view.
- Policy view issues, including missing rows and special rule/comment rendering problems.
- Snapshot restore dialogs and related UI state after asynchronous socket updates.
- Global grey overlay and spinner states that could remain blocked after compile/install actions or tree repair reloads.
- Tree info tooltip hover transitions and viewport positioning.
- Config panel tabs styling, including active custom settings state and text weight.
- `Selected firewalls` table layout in the compile/install section.
- Lock information display when user or IP values are missing.
- Version text alignment in the help panel after checking for updates.
- FWCloud deletion dialog now closes correctly after a successful forced delete.

### Added
- Node.js version control.


## [2.3.1] - 2026-01-28
### Fixed
- Node.js version in Dockerfile for Docker containers generation.
- TCP Flags labels not visible in dark mode.
- Expanded node persistence in trees.


## [2.3.0] - 2026-01-22
### Added
- Dangerous rules warnings with severity handling, firewall/cluster panel checkboxes, and dialog controls (minimize/reopen).
- Cluster node selection for DHCP, Keepalived, and HAProxy policy compilation, including Apply To handling.
- Custom drag preview and improved drag state tracking for tree and grid operations.
- Tailwind CSS and PostCSS tooling for the UI build.

### Changed
- Updated Angular dependencies and CLI; removed unused `zone.js`.
- Firewall communication ports now sync to defaults based on the selected communication type.
- Routing grids now surface and align the Apply To column (including cluster routing grids).
- Firewall recompilation now triggers when rule changes require it.
- UI styling refactors across dialogs, float labels, selects (p-select), ICMP fields, VPN panels, and tables for consistency.

### Fixed
- Iptables import dialogs and file upload panel visibility, progress, and button states.
- Log panels now resize with dialogs; policy script and install log sizing issues resolved.
- Hook script rule state toggles and tabs in the rule editor.
- Apply To dropdown overlay issues and related grid layout problems.
- Keepalived policy recursion that could cause maximum call stack errors.
- Deletion confirmation dialog visibility, SSH retry dialog closing, and firewall save without agent API key.


## [2.2.0] - 2025-09-30
### Added
- VyOS as a compiler option across firewall and cluster panels.
- Dedicated icons for IPTables, NFTables and VyOS in dropdowns and context menus.
- Button for force the lock of a FWCloud already locked by another user.
- Tree nodes status (open or closed) memory map. This feature will preserve the tree nodes status across changes between FWClouds, and VPN and Policy tabs.

### Changed
- Firewall and cluster editors now force SSH management and disable unsupported configuration, plugins and NGFW tabs whenever the VyOS compiler is selected to avoid invalid setups.
- Firewalls and clusters trees highlight nodes unavailable for VyOS deployments, greying them out to prevent unsupported operations.

### Fixed
- Disabled drag-and-drop interactions on tree nodes restricted for VyOS so they can no longer be rearranged accidentally.
- Tweaked compiler icon spacing to keep labels aligned after adding the new VyOS option.
- Don't allow certificate names begin with non alphanumeric characters.


## [2.1.3] - 2025-09-17
### Fixed
- Reuse client certificate between different VPN servers.
- Enforce CA match between VPN server certificate and new client certificate.


## [2.1.2] - 2025-09-11
### Fixed
- Unnecessary duplicated API calls in firewalls and clusters edition.
- Optimized the firewalls/clusters tree load process.


### Fixed
## [2.1.1] - 2025-09-09
### Added
- Display de users's IP and name in the FWCloud lock fail tooltip.

### Fixed
- Upgraded npm packages to the latest versions.
- Validation issue in the netmask input when create a server.
- Malfunction of the cancel button in openVPN config panel-


## [2.1.0] - 2025-09-04
### Added 
- Exclusive write access to fwclouds. Only one user can edit a fwcloud at a time; additional users accessing the same fwcloud will be placed in read-only mode.
- Integration with AI API to query firewall policies. Users can now ask questions about the rules within a policy and receive AI-generated responses.
- Configuration section for AI integration. Administrators can set up and manage the communication parameters with the AI API directly from FWCloud.
- New plugins are available to install and configure WireGuard and IPsec (based on strongSwan) directly from FWCloud.
- Multi-VPN support. In addition to OpenVPN, FWCloud can now manage WireGuard and IPsec (strongSwan) VPNs in the same way as OpenVPN.
- Cancel button for long-running actions. Users can now cancel operations that may be affected by network communication issues.
- Systemctl management for WireGuard and IPsec (strongSwan) services, allowing direct control (start, stop, restart, status, etc.) from FWCloud.

### Fixed
- Multiple bugs resolved, improving overall stability and performance.
- Updated Node.js packages to the latest versions.
- NgStyle errors in console.

### Improved
- Optimized and reduced the number of API calls, enhancing efficiency and performance.


## [2.0.11] - 2025-01-29
### Fixed 
- `import backup` button must be visible when there is not any backup available.
- `close` button was disabled when exporting backups, now is enabled.
- Problem with `login` panel, when there is login data stored in Chrome browsers. `Username` and `password` float-labels were not moving to their right position.
- `Customer` field in login panel now has `1` as a default value.


## [2.0.10] - 2025-01-12
### Fixed 
- Problem when copy/paste objects between positions and item right-clicked highlighting functionality.
- Problem when removing a node from cluster, error message was disappearing too quick and was not possible to see the information properly.


## [2.0.9] - 2024-12-04
### Fixed
- An issue where nested `confirmationService` dialogs failed to display properly, ensuring the dialog remains visible for user interaction.
Reported in the FWCloud forum: https://forum.fwcloud.net/threads/unable-to-remove-node-from-cluster.138/


## [2.0.7] - 2024-11-27
### Fixed
- Menus in the grid now display correctly even when no element is selected.
- Added `resetVisibleRulePositions` method to address drag-and-drop state issues in Firefox, clearing properties and CSS classes specific to the browser.
- Solved problem with a translation that is showing a message but Firewall name is not appearing in Firewall installation panel.
- Improved display of rules in relation to viewport and screen resolution.
- Solved problem when the fwcloud import failed it did not show the panel informing about the error.
- Updated Node.js packages to the latest versions.


## [2.0.6] - 2024-11-11
### Fixed
- `Negate position` menu option is not shown.
- Display problems with a policy with a lot of groups. 


## [2.0.5] - 2024-11-07
### Fixed
- Display error of cluster icons.


## [2.0.4] - 2024-11-07
### Fixed
- Updated Node.js packages to the latest versions.
- Temporarily fixed primeng colorpicker error. The resource images are corrupted in the package (17.18.11).
- Visual problem with the creation of rules when starting from a rule and creating a script rule or vice-versa.
- Solved scroll related issues in policy grids.
- Solved contextmenu position after calculate heights.
- Solved contextmenu working properly in small size screens.
- Adaptation of the comment editing cell to the rule size.
- Solved several system policy grids related issues.
- Interface IP editing bug.
- Display of icons and information in icon/object labels within policy rule.
- Dropdown arrow from Action/Apply visibility issue.
- `force update` menu option in manual updates.
- Solved several plugin install panel related issues.
- `+info` button issue when cluster is created with import wizard.
- Solved Sync CCD files related issues.

### Added
- Routing compilation block rules with empty object inside them.
- Warning in policy routing when add an object without data.
- ContextMenu option to manually update version of FWCloud.
- New OpenVPN options.


## [2.0.3] - 2024-10-02 
### Fixed
- Removed misplaced character in update panels.
- Comment editing cell displaying properly within a policy rule.
- Improved performance of contextmenu inside a policy grid for small size screens.
- Button sizes adjusted when adding nodes to a cluster in the Import Wizard panel.
- Modified styles in the Where Used panel (expand/collapse firewall arrows and the number of found rules).


## [2.0.2] - 2024-09-29 
### Added
- To install System policies, it has been added a panel to do that.
- Added Systemctl menu as an independent panel to manage systemctl actions for OpenVPN, DHCP, Keepalived and HAProxy.
- DHCP, Keepalived and HAProxy added to the tree as policy nodes, with their own policy grids and all the functionality which it entails.
- Added button in Firewall and Cluster editing panel, getting firewall host extra information.
- Added HAProxy plugin.

### Changed
- ESLint package properly configured into the project.
- Fresh_build_start script added in order to make clean installations easier whenever we need it.
- Upgrade version from PrimeNG and using PrimeFlex for GridCSS system. 
- OpenPGP module upgraded as well. 
- Removed not used dependencies such as jqx-splitter .
- Upgraded dependency packages versions to the last version.
- Upgraded Angular to the last Version(v18).
- Upgraded IntegralUI interface package to the new version.


## [1.9.2] - 2023-06-07
### Fixed
- Compilation error.


## [1.9.1] - 2023-06-07
### Added
- In a DEB/RPM packages based installation notify when new packages releases are available.
 
### Fixed
- After installing policy in a firewall, if we wait one minutes and install again (the same or other firewall) a `Continue process` button appear and we must press it for continue with the process. This button should not appear.
- If it is not possible to connect with the FWCloud-API instead of an `Authentication error` message generate a more meaningful error message. Now a`Connection error` message is shown with the detail: `The FWCloud-API server couldn't be reached` 


## [1.9.0] - 2023-05-12 
### Added
- Automatically generated packages by means of GitHub Actions for `deb` and `rpm` based Linux distributions.


### [1.8.1] - 2023-05-04 
### Fixed
- Error building the Angular application in the GitHub Actions CI.

### Changed
- Use Node.js 16 in the GitHub Actions workflow for generate the angular application.


### [1.8.0] - 2023-05-04 
### Added
- Automatically generated packages by means of GitHub Actions for `deb` and `rpm` based Linux distributions.


### [1.7.0] - 2023-01-30
### Added
- Firewalls/clusters menu option for direct access to `Plugins` and `NGFW tabs`.
- ISC Bind9 plugin.
- ISC DHCP plugin.
- NGFW tools tab.


### [1.6.3] - 2023-01-30 
### Fixed
- NullInjectorError in the access to the VPN management section.


### [1.6.1] - 2023-01-30 
### Added
- Context menu for the title of the FIREWALLS, OBJECTS and SERVICES boxes. This is useful if, for example, we can not retrieve the OBJECTS tree. We can use the repair tree menu option in order to solve the problem.

### Fixed
- Solved problems with the display of the checking for updates dialog.


### [1.6.0] - 2022-11-18
### Added
- Keepalived plugin.
- Suricata plugin.
- Zeek plugin.
- Elasticsearch plugin.
- Kibana plugin.
- Logstash plugin.
- Filebeat plugin.
- Web Safety Proxy plugin.
- DNS Safety plugin.
- CrowdSec plugin.
- NtopNG plugin.
  
### Fixed
- Avoid the accumulation of `EVENT_PLUGIN_PANEL_CLOSED` events.


### [1.5.5] - 2022-10-18
### Fixed
- Bug when creating a firewall/cluster by means of the import wizard.


### [1.5.4] - 2022-10-10
### Fixed
- Error in new release deploy.


### [1.5.3] - 2022-10-10
### Fix
- Allow `config` API call only after authentication.


### [1.5.2] - 2022-10-07
### Fix
- Bug that doesn't allows the creation of new firewalls/clusters with SSH communication even if th SSH communication is allowed in the API.


### [1.5.1] - 2022-10-06
### Added
- Be aware of when communication with firewalls by means of SSH protocol is disabled in the API.
- Manage messages related with the limits in the amount of FWClouds that can be created and, into each fwcloud, the amount of firewalls, clusters and nodes within a cluster.

### Fix
- Scroll in the plugin enable/disable log


### [1.5.0] - 2022-09-22
### Added
- Country and continent objects for use in the source and destination positions of a policy rule.
- Compile option for a routing policy rule.
- Check websocket communication before run websocket dependent API calls.
- Use of the websocket with the API for realtime output of scripts run in firewalls.
- Tab for OpenVPN history archiver.
- Tab for plugins manager.
- 2FA Support.
- CA and CRT comments can be modified.
- Allow the option apply to for routes and routing policy.
- Download and view the policy scripts of each firewall or cluster.

### Changed
- Improvements in communications timeout errors management.
- Allow the modification of CA an CERT comment.

### Fix
- Display problems in objects globe info with lot of items.
- Several bugs in timeout errors management.
- Syntax error in country info globe.
- The button to export backups.
- Compile option is already shown in the policy routing rules menu.
- Icons that failed after updating the icon pack are displayed correctly.
- Display correctly objects when we have lot of items in the info globe.
- URL redirection.


### [1.4.0] - 2022-04-28
### Added
- Options for enable/disable Docker, CrowdSec and Fail2Ban compatibility.
- New special Hook script rule.
- New special CrowdSec compatibility rule for IPTables/NFTables CrowdSec firewall bouncer.
- New special Fail2Ban compatibility rule.
- Button for disable object info tooltip.

### Changed
- Search by ip in openvpn server and client.
- Bottom panel of the VPN section disabled.
- Hook script rule affects column layout for SNAT and DNAT grids fixed.
- Hook Script edit panel improved.
- Firewall flag options panel redesigned.
- Cluster flag options panel redesigned.
- Short VPNs by name.

### Fix
- Fix comment persistence logic.
- Warning about circular dependency in code compilation.
- Bug in GitHub CI.


### [1.3.7] - 2022-03-24 
### Fix
- Fix component versions listing only available components


### [1.3.6] - 2022-03-18
### Added
- Generate self signed TLS certificates for Docker image.
- Enable HTTPS access in the Docker image.


### [1.3.5] - 2022-03-10
### Fixed
- Fix `fwcAppDocsURL` default config parameter.


## [1.3.4] - 2022-03-07
### Fixed
- Docker workflow optimizations. 


## [1.3.3] - 2022-03-07
### Fixed
- Bug in `fwcloud-ui` repository docker workflow. 


## [1.3.2] - 2022-03-07
### Added
- Disable/Enable update checking using configuration
- Added `Dockerfile`.


## [1.3.1] - 2022-02-11
### Added
- OpenVPNs lists are sorted by its name.
- Button for disable/enable info tooltip.
- Changed documentation directory.
- Added grid settings in order to customize columns visibility.

### Fixed
- Bug in GitHub actions script. Remove old fwcloud-ui repository content before adding the new one.
  

## [1.3.0] - 2021-12-02
### Added
- Included firewall options in order to enable FWCloud-Agent communication.
- Detect FWCloud-Agent and SSH communication errors.
- Included OpenVPN history statistics views. This feature is only available in firewalls managed with FWCloud-Agent.


## [1.2.0] - 2021-09-22
### Added
- New theming system with light/dark support
- Add support for the "Where used" functionality for routing rules and routes
- Support for keyboard shortcuts to cut/copy/paste/move/delete rules from the grid
- New support for routing policies and routing tables
- Add support for multiple compilers on firewalls, clusters and rule compilation
- Support progress bar instead of full log for the long operations
- Add socket messages support for long operations (restore snapshots, import fwclouds)
- Add rule hooks scripts management from the rule editing panel
- New dialog management, improvements on dock (minimized dialogs) component
- Add Block/Unblock VPN connection options
- Enable tree search by object name, TCP/UDP port and IP Address

### Fixed
- Improve the compile/install flag management
- Fix a bug in the view update after modifying an object
- Improve error management process
- Improved UI messages
- Fix a bug in the drag & drop system that prevented the info tooltip to appear when hovering the grid items
- Correct the styling of the FwcMessage component
- Remove incorrect context menu options
- Fix bug in dynamic panel management that prevented it to be destroyed once closed
- Fix a bug in the exported cloud file name in the export functionality
- Non controlled error when pressing the ENTER key in the item panel component
- Modify the compilation/installation flags of the firewall/cluster when one of its rules is modified (f.i. checking an option or adding a hook script)
- Bugfixes in object restrictions management


## [1.0.0] - 2021-03-18
### Added
- Update online documentation
- Add "force" deletion of FWClouds, even when they are not empty
- Add new VPN client configuration naming wizard
- Add new virtual grid component
- Add context help
- Add new 'Firewall/cluster import wizard'.
- Add 'View changes' button in the updates panel.
- Allow retyping user/password on credentials errors.
- Renew the session each 5 minutes while the user is logged.
- Start support for new error responses.
- Support cancellable requests in the iptables-save component.
- Add support for progress bar in the message component.
- Improve iptables-save component.
- New iptables-save import/export component.
- Add CHANGELOG.md file.

### Fixed
- Substitute the log component to enable virtual scrolling for a better performance when having lots of messages
- Fix a bug in the 'Duplicate' context menu option
- Replace the error message component to avoid a bug that didn't show the message after restoring a minimized dialog
- Fix VPN status component interface to fit better on screen
- Fix a bug that redirected to the cloud selection page upon socket disconnection
- Fix a bug in the logout process
- Improve file upload component
- Improve long duration api calls management
- Disable polling in socket io transports (to avoid disconnections when debugging)
- Fix bug in updating cluster nodes installation data in the batch operations manager component
- UI/icons tweaks.
- Fix wrong translations.
- Fix a bug that allowed to press the "Login" button for a few tenths of a second after having logged in successfully.
- Manage timeout on iptables-save import operation.
- Close dynamic dialogs that remained open when logging out due to outdated session.
- Deactivate unneeded VPN mesh wizard component.
- Changes in socket management.
