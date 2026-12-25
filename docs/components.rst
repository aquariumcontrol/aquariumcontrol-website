==================================
aquariumcontrol-website Components
==================================

Software module (``sw_mod`` / ``MOD__``) and per-page component inventory
(``comp`` / ``COMP__``) for ``aquariumcontrol-website``.

Each HTML file in ``aquariumcontrol-website`` is a standalone, zero-build Vue 3
application (``createApp(...).mount('#app')``) loaded directly by Apache
alongside symlinked browser libraries (``js/vue.global.prod.js``,
``js/moment.min.js``, ``js/Chart.min.js``) and communicating exclusively with
:need:`INT__rest_api`.

.. sw_mod:: AquariumControl Dynamic Web Frontend
   :id: MOD__website
   :repo: aquariumcontrol-website
   :language: javascript
   :status: valid
   :safety: none
   :security: YES
   :consists_of: COMP__website__dashboard, COMP__website__logs, COMP__website__balling, COMP__website__feed, COMP__website__heating, COMP__website__ventilation, COMP__website__refill, COMP__website__schedule
   :uses: INT__rest_api
   :version: 1

   Browser-executed Vue 3 + Chart.js web frontend comprising eight standalone
   HTML pages served by Apache over HTTPS and communicating exclusively with
   the authenticated PHP REST API (:need:`INT__rest_api`).

.. comp:: Web Dashboard & Authentication Hub
   :id: COMP__website__dashboard
   :repo: aquariumcontrol-website
   :language: javascript
   :status: valid
   :safety: none
   :security: YES
   :belongs_to: FEAT__remote_ui
   :uses: INT__rest_api
   :version: 1

   Landing page (``index.html``) providing the Basic Auth login modal
   (persisting the ``Authorization`` header in ``localStorage['aquarium_auth']``
   after verifying via ``check_auth``), 10-second live telemetry tile polling,
   four 24-hour Chart.js graphs, and navigation to all sub-pages.

.. comp:: Event Log Viewer Page
   :id: COMP__website__logs
   :repo: aquariumcontrol-website
   :language: javascript
   :status: valid
   :safety: none
   :security: NO
   :belongs_to: FEAT__remote_ui
   :uses: INT__rest_api
   :version: 1

   Unified historical log viewer (``logs.html``) parameterized via
   ``?type=refill|feed|balling`` with ``24h`` / ``7d`` trailing period toggles.

.. comp:: Balling Dosing Configuration Page
   :id: COMP__website__balling
   :repo: aquariumcontrol-website
   :language: javascript
   :status: valid
   :safety: none
   :security: NO
   :belongs_to: FEAT__remote_ui
   :uses: INT__rest_api
   :version: 1

   Configuration view (``balling-manager.html``) for inspecting and updating
   per-pump Balling mineral dosing volumes.

.. comp:: Feed Profile & Schedule Manager Page
   :id: COMP__website__feed
   :repo: aquariumcontrol-website
   :language: javascript
   :status: valid
   :safety: none
   :security: NO
   :belongs_to: FEAT__remote_ui
   :uses: INT__rest_api
   :version: 1

   Management view (``feed-manager.html``) for 10-phase feed profile CRUD,
   Chart.js phase preview, immediate remote feed execution, and feed schedule
   management.

.. comp:: Heating Control & Statistics Page
   :id: COMP__website__heating
   :repo: aquariumcontrol-website
   :language: javascript
   :status: valid
   :safety: none
   :security: NO
   :belongs_to: FEAT__remote_ui
   :uses: INT__rest_api
   :version: 1

   Configuration and analytics view (``heating-manager.html``) enforcing a
   minimum 0.5 °C hysteresis gap between switch-on and switch-off temperatures
   and plotting daily heating statistics via Chart.js.

.. comp:: Ventilation Control Page
   :id: COMP__website__ventilation
   :repo: aquariumcontrol-website
   :language: javascript
   :status: valid
   :safety: none
   :security: NO
   :belongs_to: FEAT__remote_ui
   :uses: INT__rest_api
   :version: 1

   Configuration view (``ventilation-manager.html``) for surface ventilation
   thresholds enforcing a minimum 0.5 °C hysteresis gap between switch-on and
   switch-off temperatures.

.. comp:: Refill Monitoring & Remote Control Page
   :id: COMP__website__refill
   :repo: aquariumcontrol-website
   :language: javascript
   :status: valid
   :safety: none
   :security: NO
   :belongs_to: FEAT__remote_ui
   :uses: INT__rest_api
   :version: 1

   Live refill controller status view (``refill-manager.html``) polling
   ``load_refill_state`` every 3 seconds and providing ``start``, ``stop``, and
   ``reset`` remote command buttons.

.. comp:: Actuator Schedule Manager Page
   :id: COMP__website__schedule
   :repo: aquariumcontrol-website
   :language: javascript
   :status: valid
   :safety: none
   :security: NO
   :belongs_to: FEAT__remote_ui
   :uses: INT__rest_api
   :version: 1

   Configuration view (``schedule-manager.html``) for daily operation windows
   across Balling, refill, ventilation, and heating actuators with a minimum
   1-minute start/end separation guard.

Page-to-API Architecture Overview
=================================

.. list-table::
   :header-rows: 1
   :widths: 22 24 34 20

   * - File
     - Component
     - REST API Actions (``api.php?action=...``)
     - Libraries
   * - ``index.html``
     - :need:`COMP__website__dashboard`
     - ``check_auth``, ``load_overview_signals``, ``load_time_data``
     - Vue 3, Moment, Chart.js
   * - ``logs.html``
     - :need:`COMP__website__logs`
     - ``load_refill_log``, ``load_feed_log``, ``load_balling_log``
     - Vue 3, Moment
   * - ``balling-manager.html``
     - :need:`COMP__website__balling`
     - ``load_balling_set_vals``, ``update_balling_set_vals``
     - Vue 3
   * - ``feed-manager.html``
     - :need:`COMP__website__feed`
     - ``load_feed_profiles``, ``create_feed_profile``, ``update_feed_profile``,
       ``delete_feed_profile``, ``execute_feed_profile``, ``load_feed_schedule``,
       ``create_feed_schedule_entry``, ``delete_feed_schedule_entry``
     - Vue 3, Moment, Chart.js
   * - ``heating-manager.html``
     - :need:`COMP__website__heating`
     - ``load_heating_set_vals``, ``update_heating_set_vals``, ``load_heating_stats``
     - Vue 3, Moment, Chart.js
   * - ``ventilation-manager.html``
     - :need:`COMP__website__ventilation`
     - ``load_ventilation_set_vals``, ``update_ventilation_set_vals``
     - Vue 3
   * - ``refill-manager.html``
     - :need:`COMP__website__refill`
     - ``load_refill_state``, ``set_refill_state``
     - Vue 3
   * - ``schedule-manager.html``
     - :need:`COMP__website__schedule`
     - ``load_actuator_schedule``, ``update_actuator_schedule``
     - Vue 3

Authentication & Session Notes
------------------------------

* ``index.html`` prompts for username/password via a modal dialog, computes a
  Base64 HTTP Basic Authentication header, validates it against
  ``api.php?action=check_auth``, and persists the header in
  ``localStorage['aquarium_auth']``.
* All seven manager/log sub-pages read ``localStorage['aquarium_auth']`` on
  mount and send it on every ``fetch()`` call; receiving HTTP ``401`` triggers
  re-authentication on ``index.html``.
* Because credentials are stored in browser ``localStorage``, the website must
  only be served over HTTPS on a trusted network (see :need:`INT__rest_api`).
