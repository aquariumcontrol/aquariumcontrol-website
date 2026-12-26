=====================================
Web Frontend Manual Verification Plan
=====================================

Because ``aquariumcontrol-website`` is a zero-build static Vue 3 thin client
whose backend logic and authorization are verified automatically by the Hurl
suite in ``aquariumcontrol-api``, UI verification combines:

1. **Automated Static Website-to-API Contract Check** — executed via
   ``make check-website-api`` (or ``scripts/check_website_api_contract.py`` in
   ``aquariumcontrol-doc``), confirming that every ``api.php?action=...``
   invoked in ``aquariumcontrol-website/*.html`` exists in
   ``aquariumcontrol-api/api.php``.
2. **Manual Browser Smoke-Test Checklist** — lightweight manual test cases
   (``TC__website_manual__*``) executed in a browser against a local Docker/API
   instance or Raspberry Pi after UI changes.

Automated Website-to-API Contract Check
---------------------------------------

Because the web frontend communicates exclusively with ``api.php`` over
:need:`INT__rest_api`, ``aquariumcontrol-doc`` includes a zero-dependency static
contract check (``scripts/check_website_api_contract.py``) that scans every
``api(...)`` and ``api.php?action=...`` call across
``aquariumcontrol-website/*.html`` and verifies that each referenced action
exists as a registered ``case`` in ``aquariumcontrol-api/api.php``.

Run the contract check via ``Makefile`` from ``aquariumcontrol-doc``:

.. code-block:: bash

   cd aquariumcontrol-doc
   make check-website-api

Or invoke the Python script directly (with optional path overrides):

.. code-block:: bash

   python3 scripts/check_website_api_contract.py \
       --website-dir ../aquariumcontrol-website \
       --api-dir ../aquariumcontrol-api

The check exits with status ``0`` when all referenced actions match ``api.php``,
or fails with the exact HTML filename, line number, and unknown action name if
the frontend and API drift out of sync. It also runs automatically during
``make html``, ``make strict``, and GitHub Actions CI.

Manual Browser Smoke-Test Checklist
-----------------------------------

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
   correctly for each domain.

.. test_case:: Manual Smoke Test — Balling Dosing Volume Editor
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
   the page, and confirm the updated value persisted in MariaDB.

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
