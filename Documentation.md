## Banana.Core ##

##### M:Banana.Core.Applications.ApplicationInfo.GenerateImageIcon(Banana.Core.Connection.Connection)

 Generate application icon and return the url. 

|Name | Description |
|-----|------|
|conn: ||
Returns: 



---
##### M:Banana.Core.Applications.ApplicationInfo.Uninstall(Banana.Core.Connection.Connection)

 Uninstall an application. 



---
##### M:Banana.Core.Applications.ApplicationInfo.GetJailedFilePath(Banana.Core.Connection.Connection)

 Get the path of an app. 

|Name | Description |
|-----|------|
|conn: ||
Returns: 



---
##### M:Banana.Core.Applications.ApplicationManager.GetApplicationInfo(Banana.Core.Connection.Connection,System.String,System.String)

 Get an specified application. 

|Name | Description |
|-----|------|
|conn: ||
|Name | Description |
|-----|------|
|BundleID: ||
|Name | Description |
|-----|------|
|Type: ||
Returns: 



---
##### M:Banana.Core.Applications.ApplicationManager.GetApplicationList(Banana.Core.Connection.Connection,System.String)

 Get a list with every installed application. 

|Name | Description |
|-----|------|
|conn: ||
|Name | Description |
|-----|------|
|Type: ||
Returns: 



---
##### M:Banana.Core.Applications.ApplicationManager.InstallApplicationFromIpa(Banana.Core.Connection.Connection,System.String)

 Install an application from the jailed path. 

|Name | Description |
|-----|------|
|conn: ||
|Name | Description |
|-----|------|
|path: ||


---
##### M:Banana.Core.BananaManager.#ctor

 Start an iteration with Banana.Core 



---
##### F:Banana.Core.BananaManager.BananaCoreRelease

 Current release name. * Useful for new releases * 



---
##### F:Banana.Core.BananaManager.BananaCoreFolder

 Banana core resources path. 



---
##### M:Banana.Core.BananaManager.ImportResources

 Import libraries from resources. 



---
##### M:Banana.Core.BananaManager.LoadBananaLibs

 Load external libraries from banana.core folder 



---
##### P:Banana.Core.Connection.Connection.UniqueDeviceId

 UDID from iDevice 



---
##### P:Banana.Core.Connection.Connection.DeviceName

 User device name. 



---
##### P:Banana.Core.Connection.Connection.Jailbroken

 Retrieve jailbreak status. 



---
##### P:Banana.Core.Connection.Connection.GetProductVersion

 Get iOS version in this format: 9.3.2 



---
##### P:Banana.Core.Connection.Connection.GetFirmwareVersion

 Get iBoot build 



---
##### P:Banana.Core.Connection.Connection.GetBuildNumber

 Get iOS build hexnumber 



---
##### P:Banana.Core.Connection.Connection.GetActivationState

 Get activation state. 



---
##### P:Banana.Core.Connection.Connection.GetDeviceClass

 Device class return iPod, iPad or iPhone 



---
##### P:Banana.Core.Connection.Connection.GetProductType

 Get the device type. Ex: iPhone7,1 



---
##### P:Banana.Core.Connection.Connection.GetDevicecolor

 Retrieve the color of your device. 



---
##### P:Banana.Core.Connection.Connection.GetSerialNumber

 Retrieve the serial number of the device 



---
##### P:Banana.Core.Connection.Connection.GetModelNumber

 Retrieve the model number of the device 



---
##### P:Banana.Core.Connection.Connection.GetHardwareModel

 Retrieve the model number of the device 



---
##### P:Banana.Core.Connection.Connection.GetRegionInfo

 Retrieve the region info of the device 



---
##### M:Banana.Core.Connection.Connection.GetLockdowndValue(System.String,System.String)

 Get a lockdownd information from key. 

|Name | Description |
|-----|------|
|key: ||
|Name | Description |
|-----|------|
|type: |String, Boolean, Int|
Returns: 



---
##### M:Banana.Core.Connection.Connection.Shutdown

 Shutdown iOS device. 



---
##### M:Banana.Core.Connection.Connection.Restart

 Restart iOS device. 



---
##### M:Banana.Core.Connection.Connection.Sleep

 Sleep iOS device. 



---
##### M:Banana.Core.Connection.Connection.GetSBIconState

 Retrieve an xml list with icons. 

Returns: 



---
##### M:Banana.Core.Connection.Connection.DownloadWallpaper

 Download the current wallpaper. 

Returns: 



---
##### M:Banana.Core.Connection.Connection.GetDiagnostic(System.String)

 Get a diagnostic from a specified service. 

|Name | Description |
|-----|------|
|type: ||
Returns: 



---
##### M:Banana.Core.Connection.Connection.GenerateDeviceName

 Call to lockdownd to generate device name. 



---
##### M:Banana.Core.Connection.Connection.GenerateLockdowndService

 Connect to device with Apple protocol 

Returns: 



---
##### M:Banana.Core.Connection.Connection.CloseLockdownd(System.IntPtr)

 Clear lockdownd service 

|Name | Description |
|-----|------|
|lockdownd: ||


---
##### M:Banana.Core.DeviceLogging.DeviceLogging.#ctor(Banana.Core.Connection.Connection)

 Starts logging every event that happens in your iDevice 

|Name | Description |
|-----|------|
|connection: |Your device identification.|


---
##### M:Banana.Core.DeviceLogging.DeviceLogging.#ctor(Banana.Core.Connection.Connection,Banana.Core.Libraries.MobileDevice.Callbacks.DeviceSyslogCallback_t)

 Starts logging every event that happens in your iDevice 

|Name | Description |
|-----|------|
|connection: |Your device identification.|
|Name | Description |
|-----|------|
|listener: |The function where the logging are going to be shown.|


---
##### M:Banana.Core.DeviceLogging.DeviceLogging.SetListener(Banana.Core.Libraries.MobileDevice.Callbacks.DeviceSyslogCallback_t)

 Set a listener. 

|Name | Description |
|-----|------|
|listener: ||


---
##### M:Banana.Core.DeviceLogging.DeviceLogging.Start

 Start logging interface. 



---
##### M:Banana.Core.DeviceLogging.DeviceLogging.Stop

 Stop logging interface. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_get_device_info(System.IntPtr,System.IntPtr@)

 Get device information for a connected client. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_client_new(System.IntPtr,System.IntPtr,System.IntPtr@)

 Makes a connection to the AFC service on the device 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_client_start_service(System.IntPtr,System.IntPtr@,System.String@)

 Starts a new AFC service on the specified device and connects to it 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_client_free(System.IntPtr)

 Frees up an AFC client 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_read_directory(System.IntPtr,System.String,System.Void**@)

 Gets a directory listing of the directory requested. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_get_file_info(System.IntPtr,System.String,System.Void**@)

 Gets information about a specific file. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_file_open(System.IntPtr,System.String,Banana.Core.Libraries.MobileDevice.afc_file_mode_t,System.UInt64@)

 Opens a file on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_file_close(System.IntPtr,System.UInt64)

 Closes a file on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_file_lock(System.IntPtr,System.UInt64,Banana.Core.Libraries.MobileDevice.afc_lock_op_t)

 Locks or unlocks a file on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_file_read(System.IntPtr,System.UInt64,System.IntPtr,System.UInt32,System.UInt32@)

 Attempts to the read the given number of bytes from the given file. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_file_write(System.IntPtr,System.UInt64,System.IntPtr,System.UInt32,System.UInt32@)

 Writes a given number of bytes to a file. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_file_seek(System.IntPtr,System.UInt64,System.Int64,System.Int32)

 Seeks to a given position of a pre-opened file on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_file_tell(System.IntPtr,System.UInt64,System.UInt64@)

 Returns current position in a pre-opened file on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_file_truncate(System.IntPtr,System.UInt64,System.UInt64)

 Sets the size of a file on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_remove_path(System.IntPtr,System.IntPtr)

 Deletes a file or directory. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_rename_path(System.IntPtr,System.IntPtr,System.IntPtr)

 Renames a file or directory on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_make_directory(System.IntPtr,System.IntPtr)

 Renames a file or directory on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_truncate(System.IntPtr,System.IntPtr,System.UInt64)

 Sets the size of a file on the device without prior opening it. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_make_link(System.IntPtr,Banana.Core.Libraries.MobileDevice.afc_link_type_t,System.IntPtr,System.IntPtr)

 Creates a hard link or symbolic link on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_set_file_time(System.IntPtr,System.IntPtr,System.UInt64)

 Sets the modification time of a file on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_remove_path_and_contents(System.IntPtr,System.IntPtr)

 Deletes a file or directory including possible contents. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_get_device_info_key(System.IntPtr,System.IntPtr,System.IntPtr@)

 Get a specific key of the device info list for a client connection. 



---
##### M:Banana.Core.Libraries.MobileDevice.AFC.afc_dictionary_free(System.IntPtr@)

 Frees up a char dictionary as returned by some AFC functions. 



---
##### M:Banana.Core.Libraries.MobileDevice.DiagnosticsRelay.diagnostics_relay_client_new(System.IntPtr,System.IntPtr,System.IntPtr@)

 Connects to the diagnostics_relay service on the specified device. 



---
##### M:Banana.Core.Libraries.MobileDevice.DiagnosticsRelay.diagnostics_relay_client_start_service(System.IntPtr,System.IntPtr@,System.IntPtr)

 Starts a new diagnostics_relay service on the specified device and connects to it. 



---
##### M:Banana.Core.Libraries.MobileDevice.DiagnosticsRelay.diagnostics_relay_client_free(System.IntPtr)

 Disconnects a diagnostics_relay client from the device and frees up the diagnostics_relay client data. 



---
##### M:Banana.Core.Libraries.MobileDevice.DiagnosticsRelay.diagnostics_relay_goodbye(System.IntPtr)

 Sends the Goodbye request signaling the end of communication. 



---
##### M:Banana.Core.Libraries.MobileDevice.DiagnosticsRelay.diagnostics_relay_sleep(System.IntPtr)

 Puts the device into deep sleep mode and disconnects from host. 



---
##### M:Banana.Core.Libraries.MobileDevice.DiagnosticsRelay.diagnostics_relay_restart(System.IntPtr,System.Int32)

 Restart the device and optionally show a user notification. 



---
##### M:Banana.Core.Libraries.MobileDevice.DiagnosticsRelay.diagnostics_relay_shutdown(System.IntPtr,System.Int32)

 Shutdown of the device and optionally show a user notification. 



---
##### M:Banana.Core.Libraries.MobileDevice.DiagnosticsRelay.diagnostics_relay_request_diagnostics(System.IntPtr,System.IntPtr,System.IntPtr@)

 ??? 



---
##### M:Banana.Core.Libraries.MobileDevice.DiagnosticsRelay.diagnostics_relay_query_mobilegestalt(System.IntPtr,System.IntPtr,System.IntPtr@)

 ??? 



---
##### M:Banana.Core.Libraries.MobileDevice.DiagnosticsRelay.diagnostics_relay_query_ioregistry_entry(System.IntPtr,System.IntPtr,System.IntPtr,System.IntPtr@)

 ??? 



---
##### M:Banana.Core.Libraries.MobileDevice.DiagnosticsRelay.diagnostics_relay_query_ioregistry_plane(System.IntPtr,System.IntPtr,System.IntPtr@)

 ??? 



---
##### M:Banana.Core.Libraries.MobileDevice.FileRelay.file_relay_client_new(System.IntPtr,System.IntPtr,System.IntPtr@)

 Connects to the file_relay service on the specified device. 



---
##### M:Banana.Core.Libraries.MobileDevice.FileRelay.file_relay_client_start_service(System.IntPtr,System.IntPtr@,System.IntPtr)

 Starts a new file_relay service on the specified device and connects to it. 



---
##### M:Banana.Core.Libraries.MobileDevice.FileRelay.file_relay_client_free(System.IntPtr)

 Disconnects a file_relay client from the device and frees up the file_relay client data. 



---
##### M:Banana.Core.Libraries.MobileDevice.FileRelay.file_relay_request_sources(System.IntPtr,System.String[],System.IntPtr@)

 Request data for the given sources. 



---
##### M:Banana.Core.Libraries.MobileDevice.FileRelay.file_relay_request_sources_timeout(System.IntPtr,System.Void**,System.IntPtr@,System.UInt32)

 Request data for the given sources. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_client_new(System.IntPtr,System.IntPtr,System.IntPtr@)

 Connects to the installation_proxy service on the specified device. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_client_start_service(System.IntPtr,System.IntPtr@,System.IntPtr)

 Starts a new installation_proxy service on the specified device and connects to it. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_client_free(System.IntPtr)

 Disconnects an installation_proxy client from the device and frees up the installation_proxy client data. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_browse(System.IntPtr,System.IntPtr,System.IntPtr@)

 List installed applications. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_install(System.IntPtr,System.IntPtr,System.IntPtr,System.IntPtr,System.IntPtr)

 Install an application on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_upgrade(System.IntPtr,System.IntPtr,System.IntPtr,System.IntPtr,System.Void*@)

 Upgrade an application on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_uninstall(System.IntPtr,System.IntPtr,System.IntPtr,System.IntPtr,System.IntPtr)

 Uninstall an application from the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_lookup_archives(System.IntPtr,System.IntPtr,System.IntPtr@)

 List archived applications. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_archive(System.IntPtr,System.IntPtr,System.IntPtr,System.IntPtr,System.IntPtr)

 Archive an application on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_restore(System.IntPtr,System.IntPtr,System.IntPtr,System.IntPtr,System.IntPtr)

 Restore a previously archived application on the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_remove_archive(System.IntPtr,System.IntPtr,System.IntPtr,System.IntPtr,System.Void*@)

 Removes a previously archived application from the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_client_options_new

 Create a new client_options plist. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_client_options_add(System.IntPtr,System.String,System.String,System.String)

 Add one or more new key:value pairs to the given client_options 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_client_options_free(System.IntPtr)

 Free client_options plist. 



---
##### M:Banana.Core.Libraries.MobileDevice.InstallationProxy.instproxy_client_get_path_for_bundle_identifier(System.IntPtr,System.IntPtr,System.IntPtr@)

 Query the device for the path of an application. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_client_new(System.IntPtr,System.IntPtr@,System.IntPtr)

 Creates a new lockdownd client for the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_client_new_with_handshake(System.IntPtr,System.IntPtr@,System.IntPtr)

 Creates a new lockdownd client for the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_client_free(System.IntPtr)

 Closes the lockdownd client session if one is running and frees up the lockdownd_client struct. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_query_type(System.IntPtr@,System.IntPtr@)

 Query the type of the service daemon. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_get_value(System.IntPtr,System.IntPtr,System.IntPtr,System.IntPtr@)

 Retrieves a preferences plist using an optional domain and/or key name. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_set_value(System.IntPtr@,System.IntPtr,System.IntPtr,System.IntPtr@)

 Sets a preferences value using a plist and optional by domain and/or key name. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_remove_value(System.IntPtr@,System.IntPtr,System.IntPtr)

 Removes a preference node by domain and/or key name. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_start_service(System.IntPtr,System.IntPtr,System.IntPtr@)

 Requests to start a service and retrieve it's port on success. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_start_service_with_escrow_bag(System.IntPtr,System.IntPtr,System.IntPtr@)

 Requests to start a service and retrieve it's port on success. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_start_session(System.IntPtr,System.IntPtr,System.IntPtr@,System.Int32@)

 Opens a session with lockdownd and switches to SSL mode if device wants it. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_stop_session(System.IntPtr,System.IntPtr)

 Closes the lockdownd session by sending the StopSession request. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_send(System.IntPtr,System.IntPtr@)

 Sends a plist to lockdownd. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_receive(System.IntPtr,System.IntPtr@)

 Receives a plist from lockdownd. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_pair(System.IntPtr,System.IntPtr)

 Creates a new lockdownd client for the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_validate_pair(System.IntPtr,System.IntPtr)

 Creates a new lockdownd client for the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_unpair(System.IntPtr,System.IntPtr)

 Delete lockdownd client for the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_activate(System.IntPtr,System.IntPtr)

 Activates the device. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_deactivate(System.IntPtr)

 Deactivates the device, returning it to the locked "Activate with iTunes" screen. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_enter_recovery(System.IntPtr)

 Enter recovery mode 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_goodbye(System.IntPtr)

 Sends the Goodbye request to lockdownd signaling the end of communication. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_client_set_label(System.IntPtr,System.IntPtr)

 Sets the label to send for requests to lockdownd. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_get_device_udid(System.IntPtr,System.IntPtr@)

 Returns the unique id of the device from lockdownd. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_get_device_name(System.IntPtr,System.IntPtr@)

 Get device name 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_get_sync_data_classes(System.IntPtr,System.IntPtr@,System.Int32)

 Calculates and returns the data classes the device supports from lockdownd. 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_data_classes_free(System.IntPtr@)

 Frees memory of an allocated array of data classes as returned by lockdownd_get_sync_data_classes() 



---
##### M:Banana.Core.Libraries.MobileDevice.Lockdownd.lockdownd_service_descriptor_free(System.IntPtr)

 Frees memory of a service descriptor as returned by lockdownd_start_service() 



---
##### M:Banana.Core.Libraries.MobileDevice.Misagent.misagent_client_new(System.IntPtr,System.IntPtr,System.IntPtr@)

 Connects to the misagent service on the specified device. 



---
##### M:Banana.Core.Libraries.MobileDevice.Misagent.misagent_client_start_service(System.IntPtr,System.IntPtr@,System.IntPtr)

 Starts a new misagent service on the specified device and connects to it. 



---
##### M:Banana.Core.Libraries.MobileDevice.Misagent.misagent_client_free(System.IntPtr)

 Disconnects an misagent client from the device and frees up the misagent client data. 



---
##### M:Banana.Core.Libraries.MobileDevice.Misagent.misagent_install(System.IntPtr,System.IntPtr)

 Installs the given provisioning profile. 



---
##### M:Banana.Core.Libraries.MobileDevice.Misagent.misagent_copy(System.IntPtr,System.IntPtr@)

 Retrieves an array of all installed provisioning profiles. 



---
##### M:Banana.Core.Libraries.MobileDevice.Misagent.misagent_remove(System.IntPtr,System.IntPtr)

 Removes a given provisioning profile. 



---
##### M:Banana.Core.Libraries.MobileDevice.Misagent.misagent_get_status_code(System.IntPtr)

 Retrieves the status code from the last operation. 



---
##### M:Banana.Core.Libraries.MobileDevice.MobileDevice.idevice_set_debug_level(System.Int32)

 Debugging 



---
##### M:Banana.Core.Libraries.MobileDevice.MobileDevice.idevice_event_subscribe(Banana.Core.Libraries.MobileDevice.Callbacks.DeviceEventCallback_t,System.IntPtr@)

 Register a callback function that will be called when device add/remove events occur. 



---
##### M:Banana.Core.Libraries.MobileDevice.MobileDevice.idevice_event_unsubscribe

 Release the event callback function that has been registered with idevice_event_subscribe() 



---
##### M:Banana.Core.Libraries.MobileDevice.MobileDevice.idevice_get_device_list(System.IntPtr@,System.Int32@)

 Get a list of currently available devices. 



---
##### M:Banana.Core.Libraries.MobileDevice.MobileDevice.idevice_new(System.IntPtr@,System.IntPtr)

 Creates an idevice_t structure for the device specified by udid, if the device is available. 



---
##### M:Banana.Core.Libraries.MobileDevice.MobileDevice.idevice_free(System.IntPtr)

 Cleans up an idevice structure, then frees the structure itself. 



---
##### M:Banana.Core.Libraries.MobileDevice.MobileDevice.idevice_connect(System.IntPtr,System.UInt16,System.IntPtr@)

 Set up a connection to the given device. 



---
##### M:Banana.Core.Libraries.MobileDevice.MobileDevice.idevice_disconnect(System.IntPtr)

 Set up a connection to the given device. 



---
##### M:Banana.Core.Libraries.MobileDevice.MobileDevice.idevice_connection_send(System.IntPtr,System.IntPtr,System.UInt32,System.UInt32@)

 Send data to a device via the given connection. 



---
##### M:Banana.Core.Libraries.MobileDevice.MobileDevice.idevice_connection_receive_timeout(System.IntPtr,System.IntPtr,System.UInt32,System.UInt32@,System.UInt32)

 Receive data from a device via the given connection. 



---
##### M:Banana.Core.Libraries.MobileDevice.MobileDevice.idevice_connection_enable_ssl(System.IntPtr)

 Enables SSL for the given connection. 



---
##### M:Banana.Core.Libraries.MobileDevice.SBServices.sbservices_client_start_service(System.IntPtr,System.IntPtr@,System.String)

 Starts a new sbservices service on the specified device and connects to it. 



---
##### M:Banana.Core.Libraries.MobileDevice.SBServices.sbservices_get_icon_pngdata(System.IntPtr,System.String,System.Char*@,System.UInt64@)

 Get the icon of the specified app as PNG data. 



---
##### M:Banana.Core.Libraries.MobileDevice.SBServices.sbservices_get_home_screen_wallpaper_pngdata(System.IntPtr,System.Char*@,System.UInt64@)

 Get the home screen wallpaper as PNG data. 



---
##### M:Banana.Core.Libraries.MobileDevice.SBServices.sbservices_get_icon_state(System.IntPtr,System.IntPtr@,System.String)

 Gets the icon state of the connected device. 



---
##### M:Banana.Core.Libraries.MobileDevice.SBServices.sbservices_set_icon_state(System.IntPtr,System.IntPtr)

 Set icon state of the connected device. 



---
##### M:Banana.Core.Libraries.MobileDevice.Syslog.syslog_relay_client_new(System.IntPtr,System.IntPtr,System.IntPtr@)

 Connects to the syslog_relay service on the specified device. 

|Name | Description |
|-----|------|
|device: ||
|Name | Description |
|-----|------|
|service: ||
|Name | Description |
|-----|------|
|client: ||
Returns: 



---
##### M:Banana.Core.Libraries.MobileDevice.Syslog.syslog_relay_client_start_service(System.IntPtr,System.IntPtr@,System.IntPtr)

 Starts a new syslog_relay service on the specified device and connects to it. 

|Name | Description |
|-----|------|
|device: ||
|Name | Description |
|-----|------|
|client: ||
|Name | Description |
|-----|------|
|label: ||
Returns: 



---
##### M:Banana.Core.Libraries.MobileDevice.Syslog.syslog_relay_client_free(System.IntPtr)

 Disconnects a syslog_relay client from the device and frees up the syslog_relay client data. 

|Name | Description |
|-----|------|
|client: ||
Returns: 



---
##### M:Banana.Core.Libraries.MobileDevice.Syslog.syslog_relay_start_capture(System.IntPtr,Banana.Core.Libraries.MobileDevice.Callbacks.DeviceSyslogCallback_t,System.IntPtr@)

 Starts capturing the syslog of the device using a callback. 

|Name | Description |
|-----|------|
|client: ||
Returns: 



---
##### M:Banana.Core.Libraries.MobileDevice.Syslog.syslog_relay_stop_capture(System.IntPtr)

 Stops capturing the syslog of the device using a callback. 

|Name | Description |
|-----|------|
|client: ||
Returns: 



---
##### M:Banana.Core.Libraries.StringUtils.StringUtils.PtrToString(System.IntPtr)

 IntPtr to normal ansi string. 

|Name | Description |
|-----|------|
|ptr: ||
Returns: 



---
##### M:Banana.Core.Libraries.StringUtils.StringUtils.FixString(System.String)

 Patch random characters error. 

|Name | Description |
|-----|------|
|ptr: ||
Returns: 



---
##### M:Banana.Core.Libraries.StringUtils.StringUtils.StringToPtr(System.String)

 Get a pointer from string. 

|Name | Description |
|-----|------|
|x: ||
Returns: 



---
# T:Banana.Core.Properties.Resources

 A strongly-typed resource class, for looking up localized strings, etc. 



---
##### P:Banana.Core.Properties.Resources.ResourceManager

 Returns the cached ResourceManager instance used by this class. 



---
##### P:Banana.Core.Properties.Resources.Culture

 Overrides the current thread's CurrentUICulture property for all resource lookups using this strongly typed resource class. 



---
##### P:Banana.Core.Properties.Resources.libcurl_4

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.libeay32

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.libgcc_s_dw2_1

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.libiconv_2

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.libideviceactivation_2

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.libimobiledevice

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.libirecovery

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.libplist

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.libusbmuxd

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.libxml2_2

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.libzip_2

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.readline5

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.ssleay32

 Looks up a localized resource of type System.Byte[]. 



---
##### P:Banana.Core.Properties.Resources.zlib1

 Looks up a localized resource of type System.Byte[]. 



---
##### M:Banana.Core.Stream.DeviceDirectory.DeleteDirectory(Banana.Core.Connection.Connection,System.String,System.Boolean)

 Delete directory. 

|Name | Description |
|-----|------|
|conn: |iDevice connection class|
|Name | Description |
|-----|------|
|path: |Path to the file.|
|Name | Description |
|-----|------|
|recursive: |Subdirectories?|


---
##### M:Banana.Core.Stream.DeviceDirectory.CreateDirectory(Banana.Core.Connection.Connection,System.String)

 Create a new directory with the name "path" 

|Name | Description |
|-----|------|
|conn: ||
|Name | Description |
|-----|------|
|path: ||


---
##### M:Banana.Core.Stream.DeviceDirectory.Rename(Banana.Core.Connection.Connection,System.String,System.String)

 Rename folder. 

|Name | Description |
|-----|------|
|conn: ||
|Name | Description |
|-----|------|
|from: ||
|Name | Description |
|-----|------|
|to: ||


---
##### M:Banana.Core.Stream.DeviceDirectory.GetPathInformation(Banana.Core.Connection.Connection,System.String)

 Get files in directory. 

|Name | Description |
|-----|------|
|conn: ||
|Name | Description |
|-----|------|
|path: ||
Returns: 



---
##### M:Banana.Core.Stream.DeviceFile.#ctor(Banana.Core.Connection.Connection,System.String,Banana.Core.Libraries.MobileDevice.afc_file_mode_t)

 Create a new deviicefile. 

|Name | Description |
|-----|------|
|conn: |Device connection.|
|Name | Description |
|-----|------|
|path: |Path to the file.|
|Name | Description |
|-----|------|
|mode: |File access mode.|


---
##### M:Banana.Core.Stream.DeviceFile.GenerateDeviceFileInfo(System.String)

 Easy function to make accesible information from DeviceFile 

|Name | Description |
|-----|------|
|path: ||


---
##### M:Banana.Core.Stream.DeviceFile.Close

 Close a file to unlock it. 



---
##### F:Banana.Core.Stream.DeviceFile._handle

 File handle ID. 



---
##### F:Banana.Core.Stream.DeviceFile._afcClient

 AFC client type. 



---
##### F:Banana.Core.Stream.DeviceFile._deviceFileInfo

 An array with device file info. 



---
##### M:Banana.Core.Stream.DeviceFile.ReadToEnd

 Get content from start to end. 

Returns: 



---
##### M:Banana.Core.Stream.DeviceFile.Write(System.Byte[])

 Write information to device. 

|Name | Description |
|-----|------|
|s: ||


---
##### M:Banana.Core.Stream.DeviceFile.Read(System.UInt32,System.UInt32)

 Useful function to get content from a file 

|Name | Description |
|-----|------|
|offset: |Start point|
|Name | Description |
|-----|------|
|end: |End point|
Returns: 



---
##### M:Banana.Core.Stream.DeviceFile.SetPosition(System.Int32)

 Set file pointer to 'pos' 

|Name | Description |
|-----|------|
|pos: ||


---
##### M:Banana.Core.Stream.DeviceFile.Rewind

 Reset file pointer. 



---
##### P:Banana.Core.Stream.DeviceFile.Length

 File size. 



---
##### P:Banana.Core.Stream.DeviceFile.CreationTime

 File creation time. 



---
##### P:Banana.Core.Stream.DeviceFile.LastModifiedTime

 Last modified time. 



---
##### M:Banana.Core.Stream.DeviceFile.CopyFileFromHostToDevice(Banana.Core.Connection.Connection,System.String,System.String)

 Copy a file from your computer to your device. 

|Name | Description |
|-----|------|
|hostPath: ||
|Name | Description |
|-----|------|
|devicePath: ||


---
##### M:Banana.Core.Stream.DeviceFile.CopyfileFromDeviceToHost(Banana.Core.Connection.Connection,System.String,System.String)

 Copy a file from your device to your computer. 

|Name | Description |
|-----|------|
|hostPath: ||
|Name | Description |
|-----|------|
|devicePath: ||


---



