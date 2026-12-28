=====================================
Web Frontend Verification & Test Plan
=====================================

Component Test Plan for :need:`MOD__website` (``aquariumcontrol-website``). For
the system-wide verification strategy, see :doc:`/system/test_plan`.

Scope & Test Levels
===================

Because ``aquariumcontrol-website`` is a zero-build static Vue 3 thin client
whose backend logic and authorization are verified automatically by the Hurl
suite in :doc:`/_components/api/verification`, UI verification combines two
levels covering all 9 frontend requirements (:doc:`requirements/index`):

#. **Automated Static Website-to-API Contract Check** — verifies that every
   ``api.php?action=...`` invoked across all 8 HTML pages exists in
   ``aquariumcontrol-api/api.php``.
#. **Manual Browser Smoke-Test Checklist** — lightweight manual test cases
   (``TC__website_manual__*``) executed in a browser against a local Docker/API
   instance or Raspberry Pi after UI changes.

Test Methodologies & Tools
==========================

* **Static Contract Verification (CI-Enforced):** Zero-dependency Python
  script ``scripts/check_website_api_contract.py`` (in ``aquariumcontrol-doc``)
  scans every ``api(...)`` and ``api.php?action=...`` call across
  ``aquariumcontrol-website/*.html`` and matches it against registered
  ``case`` labels in ``aquariumcontrol-api/api.php``.
* **Interactive Browser Smoke Testing:** Exercising authentication, 401
  re-prompts, Chart.js rendering, client-side hysteresis guards, and CRUD flows
  using browser DevTools against a live API instance.

Test Environment & Execution
============================

Run the static Website-to-API contract check via ``Makefile`` from
``aquariumcontrol-doc``:

.. code-block:: bash

   cd aquariumcontrol-doc
   make check-website-api

Or invoke the Python script directly (with optional path overrides):

.. code-block:: bash

   python3 scripts/check_website_api_contract.py \
       --website-dir ../aquariumcontrol-website \
       --api-dir ../aquariumcontrol-api

For interactive browser smoke testing, serve the static HTML pages alongside
either the local Docker API container (:doc:`/_components/api/verification`) or
the Raspberry Pi Apache instance and walk through the manual checklist below.

Quality Gates & Known Limitations
=================================

* **CI gate:** ``make check-website-api`` runs automatically during
  ``make html``, ``make strict``, and GitHub Actions CI, exiting non-zero with
  the exact HTML filename, line number, and unknown action name on drift.
* **Known limitations:** Automated headless browser UI tests (e.g., Playwright
  or Cypress) are intentionally omitted to preserve the zero-build,
  zero-Node-dependency architecture of ``aquariumcontrol-website``; visual and
  DOM behavior is verified via the manual checklist below.

Traceable Test Cases
====================

.. test_case:: Manual Smoke Test — Login Modal, Storage & 401 Re-Prompt
   :id: TC__website_manual__auth_session_handling
   :repo: aquariumcontrol-website
   :test_level: manual
   :framework: manual
   :file: index.html
   :result: not_run
   :fully_verifies: SW_REQ__website__auth_session_handling
   :tags: website_manual
   :version: 1

   Clear ``localStorage``, open ``index.html``, verify invalid credentials
   display an error message, submit valid credentials, confirm
   ``localStorage['aquarium_auth']`` is populated and the modal closes, then
   tamper with the stored token and confirm HTTP ``401`` re-opens the login
   dialog.

.. test_case:: Manual Smoke Test — Live Dashboard Tiles & 24h Charts
   :id: TC__website_manual__live_dashboard_and_charts
   :repo: aquariumcontrol-website
   :test_level: manual
   :framework: manual
   :file: index.html
   :result: not_run
   :fully_verifies: SW_REQ__website__live_dashboard_and_charts
   :tags: website_manual
   :version: 1

   Open ``index.html`` after login, confirm all six live status tiles populate
   and refresh every 10 seconds in browser DevTools, and verify all four
   Chart.js 24-hour graphs render without console errors.

.. test_case:: Manual Smoke Test — Historical Event Log Viewer
   :id: TC__website_manual__event_log_viewer
   :repo: aquariumcontrol-website
   :test_level: manual
   :framework: manual
   :file: logs.html
   :result: not_run
   :fully_verifies: SW_REQ__website__event_log_viewer
   :tags: website_manual
   :version: 1

   Open ``logs.html?type=refill``, ``?type=feed``, and ``?type=balling``,
   switch between ``24h`` and ``7d`` periods, and confirm formatted rows load
   correctly for each domain, including the **Aborted** column rendered as
   ``no`` for ``false`` and ``yes`` for ``true``.

.. test_case:: Manual Smoke Test — Balling Dosing Editor & Execution
   :id: TC__website_manual__balling_configuration
   :repo: aquariumcontrol-website
   :test_level: manual
   :framework: manual
   :file: balling-manager.html
   :result: not_run
   :fully_verifies: SW_REQ__website__balling_configuration
   :tags: website_manual
   :version: 1

   Open ``balling-manager.html``, modify a pump's dosing volume, save, reload
   the page to confirm the updated value persisted in MariaDB, and click
   **Execute Now** to verify ``execute_balling_profile`` dispatches manual
   dosing for the selected pump.

.. test_case:: Manual Smoke Test — Feed Profiles, Execution & Schedule
   :id: TC__website_manual__feed_profile_and_schedule_management
   :repo: aquariumcontrol-website
   :test_level: manual
   :framework: manual
   :file: feed-manager.html
   :result: not_run
   :fully_verifies: SW_REQ__website__feed_profile_and_schedule_management
   :tags: website_manual
   :version: 1

   Open ``feed-manager.html``, create a test profile, edit a phase and verify
   the Chart.js preview updates, save, trigger remote execution, add and delete
   a schedule entry, and delete the test profile.

.. test_case:: Manual Smoke Test — Heating Hysteresis Guard & Stats Chart
   :id: TC__website_manual__heating_control_and_stats
   :repo: aquariumcontrol-website
   :test_level: manual
   :framework: manual
   :file: heating-manager.html
   :result: not_run
   :fully_verifies: SW_REQ__website__heating_control_and_stats
   :tags: website_manual
   :version: 1

   Open ``heating-manager.html``, drag or enter switch-on and switch-off
   temperatures closer than 0.5 °C and confirm the UI clamps them to maintain
   at least a 0.5 °C gap; save and reload, and confirm the heating statistics
   chart renders.

.. test_case:: Manual Smoke Test — Ventilation Hysteresis Guard
   :id: TC__website_manual__ventilation_control
   :repo: aquariumcontrol-website
   :test_level: manual
   :framework: manual
   :file: ventilation-manager.html
   :result: not_run
   :fully_verifies: SW_REQ__website__ventilation_control
   :tags: website_manual
   :version: 1

   Open ``ventilation-manager.html``, attempt to move switch-on below
   ``offTemp + 0.5 °C`` and confirm the client-side hysteresis guard clamps the
   input; save and reload to confirm persistence.

.. test_case:: Manual Smoke Test — Refill Live State & Commands
   :id: TC__website_manual__refill_monitoring_and_control
   :repo: aquariumcontrol-website
   :test_level: manual
   :framework: manual
   :file: refill-manager.html
   :result: not_run
   :fully_verifies: SW_REQ__website__refill_monitoring_and_control
   :tags: website_manual
   :version: 1

   Open ``refill-manager.html``, confirm the refill state updates every 3
   seconds, and exercise the ``start``, ``stop``, and ``reset`` buttons against
   the API endpoint.

.. test_case:: Manual Smoke Test — Actuator Schedule Windows
   :id: TC__website_manual__actuator_schedule_configuration
   :repo: aquariumcontrol-website
   :test_level: manual
   :framework: manual
   :file: schedule-manager.html
   :result: not_run
   :fully_verifies: SW_REQ__website__actuator_schedule_configuration
   :tags: website_manual
   :version: 1

   Open ``schedule-manager.html``, verify start/end sliders enforce a minimum
   1-minute separation, toggle active flags, save all four windows, and reload
   to confirm persistence.
