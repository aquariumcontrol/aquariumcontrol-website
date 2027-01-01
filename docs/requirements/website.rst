==============================
Web Frontend Software Behavior
==============================

Capability-level software requirements (``sw_req``) for the eight standalone
Vue 3 pages under :need:`MOD__website`.

.. sw_req:: Authenticate User Session and Persist Basic Auth Header
   :id: SW_REQ__website__auth_session_handling
   :reqtype: Non-Functional
   :safety: none
   :security: YES
   :status: valid
   :repo: aquariumcontrol-website
   :satisfied_by: COMP__website__dashboard
   :derived_from: SYS_REQ__api__authenticate_requests
   :verification_method: demonstration
   :tags: needs_impl
   :version: 1

   ``index.html`` shall display a login modal when no stored authorization
   header is present, validate entered credentials against
   ``api.php?action=check_auth`` using HTTP Basic Authentication, persist valid
   credentials in ``localStorage['aquarium_auth']`` for use across all web
   pages, and re-open the login prompt on HTTP ``401`` responses.

.. sw_req:: Display Live Overview Tiles and 24-Hour Telemetry Charts
   :id: SW_REQ__website__live_dashboard_and_charts
   :reqtype: Functional
   :safety: none
   :security: NO
   :status: valid
   :repo: aquariumcontrol-website
   :satisfied_by: COMP__website__dashboard
   :derived_from: SYS_REQ__api__expose_telemetry_and_config
   :verification_method: demonstration
   :tags: needs_impl
   :version: 1

   Once authenticated, ``index.html`` shall poll
   ``api.php?action=load_overview_signals`` every 10 seconds to update the six
   live status tiles (water temperature, pH, conductivity, tank level, heating,
   and ventilation) with status-colored tile borders (green when tank level is
   ``HIGH``, yellow when tank level is ``LOW``, red when heating is ``ON``, and
   blue when ventilation is ``ON``), fetch ``api.php?action=load_time_data``,
   and render four 24-hour Chart.js line charts (temperature, pH, conductivity,
   and ambient conditions).

.. sw_req:: Display Filtered Historical Event Logs
   :id: SW_REQ__website__event_log_viewer
   :reqtype: Functional
   :safety: none
   :security: NO
   :status: valid
   :repo: aquariumcontrol-website
   :satisfied_by: COMP__website__logs
   :derived_from: SYS_REQ__api__expose_telemetry_and_config
   :verification_method: demonstration
   :tags: needs_impl
   :version: 1

   ``logs.html`` shall select the log domain via the ``type`` query parameter
   (``refill``, ``feed``, or ``balling``), fetch the corresponding
   ``load_*_log`` endpoint for the user-selected trailing period (``24h`` or
   ``7d``), and render formatted tabular records including an **Aborted**
   column visualizing ``false`` as ``no`` and ``true`` as ``yes``.

.. sw_req:: View, Update, and Execute Balling Dosing Profiles
   :id: SW_REQ__website__balling_configuration
   :reqtype: Functional
   :safety: none
   :security: NO
   :status: valid
   :repo: aquariumcontrol-website
   :satisfied_by: COMP__website__balling
   :derived_from: SYS_REQ__api__expose_telemetry_and_config, SYS_REQ__mineral__execute_manual_dosing
   :verification_method: demonstration
   :tags: needs_impl
   :version: 1

   ``balling-manager.html`` shall load all Balling pump setpoints via
   ``load_balling_set_vals``, allow the operator to edit and persist individual
   pump dosing volumes via ``POST update_balling_set_vals``, and trigger
   immediate manual dosing for a pump via ``execute_balling_profile``.

.. sw_req:: Manage Feed Profiles, Execution, and Feed Schedule
   :id: SW_REQ__website__feed_profile_and_schedule_management
   :reqtype: Functional
   :safety: none
   :security: NO
   :status: valid
   :repo: aquariumcontrol-website
   :satisfied_by: COMP__website__feed
   :derived_from: SYS_REQ__api__expose_telemetry_and_config, SYS_REQ__food__execute_remote_profile
   :verification_method: demonstration
   :tags: needs_impl
   :version: 1

   ``feed-manager.html`` shall load feed profiles and feed schedule entries,
   support creating, editing (all ten pause/feed phases with a Chart.js phase
   preview), and deleting profiles with confirmation prompts, trigger immediate
   remote feeding via ``execute_feed_profile``, and create or delete scheduled
   feed events.

.. sw_req:: Configure Heating Thresholds with Hysteresis Guard and Plot Statistics
   :id: SW_REQ__website__heating_control_and_stats
   :reqtype: Functional
   :safety: none
   :security: NO
   :status: valid
   :repo: aquariumcontrol-website
   :satisfied_by: COMP__website__heating
   :derived_from: SYS_REQ__api__expose_telemetry_and_config
   :verification_method: demonstration
   :tags: needs_impl
   :version: 1

   ``heating-manager.html`` shall load and update heating temperature
   thresholds via ``load_heating_set_vals`` and ``update_heating_set_vals``
   while enforcing a client-side minimum 0.5 °C hysteresis gap
   (``offTemp >= onTemp + 0.5``), and shall plot daily heating energy and
   temperature averages from ``load_heating_stats`` using Chart.js.

.. sw_req:: Configure Surface Ventilation Thresholds with Hysteresis Guard
   :id: SW_REQ__website__ventilation_control
   :reqtype: Functional
   :safety: none
   :security: NO
   :status: valid
   :repo: aquariumcontrol-website
   :satisfied_by: COMP__website__ventilation
   :derived_from: SYS_REQ__api__expose_telemetry_and_config
   :verification_method: demonstration
   :tags: needs_impl
   :version: 1

   ``ventilation-manager.html`` shall load and update surface ventilation
   temperature thresholds via ``load_ventilation_set_vals`` and
   ``update_ventilation_set_vals`` while enforcing a client-side minimum 0.5 °C
   hysteresis gap (``onTemp >= offTemp + 0.5``).

.. sw_req:: Monitor Live Refill State and Issue Remote Refill Commands
   :id: SW_REQ__website__refill_monitoring_and_control
   :reqtype: Functional
   :safety: none
   :security: NO
   :status: valid
   :repo: aquariumcontrol-website
   :satisfied_by: COMP__website__refill
   :derived_from: SYS_REQ__water__reset_errors_remotely, SYS_REQ__water__start_remotely, SYS_REQ__water__stop_remotely
   :verification_method: demonstration
   :tags: needs_impl
   :version: 1

   ``refill-manager.html`` shall poll ``load_refill_state`` every 3 seconds to
   display the current refill controller state and provide operator controls to
   send ``start``, ``stop``, and ``reset`` commands via ``set_refill_state``.

.. sw_req:: Configure Daily Actuator Operation Windows
   :id: SW_REQ__website__actuator_schedule_configuration
   :reqtype: Functional
   :safety: none
   :security: NO
   :status: valid
   :repo: aquariumcontrol-website
   :satisfied_by: COMP__website__schedule
   :derived_from: SYS_REQ__api__expose_telemetry_and_config
   :verification_method: demonstration
   :tags: needs_impl
   :version: 1

   ``schedule-manager.html`` shall load all four actuator operation windows
   (Balling, refill, ventilation, heating) via ``load_actuator_schedule``,
   enforce at least a 1-minute separation between start and end times, and save
   all four windows together via ``POST update_actuator_schedule``.
