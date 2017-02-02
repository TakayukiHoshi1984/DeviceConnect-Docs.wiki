# AWSIoT DevicePlugin

## 1.標準プロファイル
<table>
  <tr>
    <td>プロファイル名</td>
    <td>API名</td>
    <td>メソッド</td>
    <td>Android</td>
    <td>iOS</td>
  </tr>
  <!-- System -->
  <tr>
    <td rowspan=5>System</td>
    <td>System API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Device System API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Device System Wakeup API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>System Event Unregister API</td>
    <td>DELETE</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>System Show Keyword API</td>
    <td>PUT</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <!-- Service Information -->
  <tr>
    <td>Service Information</td>
    <td>Service Information API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <!-- Service Discovery -->
  <tr>
    <td rowspan=2>Service Discovery</td>
    <td>Service Discovery API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Service Discovery Status Change Event API</td>
    <td>EVENT</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <!-- Battery -->
  <tr>
    <td rowspan=7>Battery</td>
    <td>Battery Status API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Battery Status Charging API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Battery Status Charging Time API</td>
    <td>GET</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>Battery Status Discharging Time API</td>
    <td>GET</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>Battery Status Level API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Battery Status Charging Change Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Battery Status Change Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
   <!-- Connect -->
  <tr>
    <td rowspan=18>Connect</td>
    <td rowspan=3>WiFi Connect API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>WiFI Connect Status Change Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
   <tr>
    <td rowspan=3>Bluetooth Connect API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td> Bluetooth Connect Status Change Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
   <tr>
    <td rowspan=2>Bluetooth Discoverable Status API</td>
    <td>PUT</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>×</td>
    <td>×</td>
  </tr>
   <tr>
    <td rowspan=3>NFC Connect API</td>
    <td>GET</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>NFC Connect Status Change Event API</td>
    <td>EVENT</td>
    <td>×</td>
    <td>×</td>
  </tr>
   <tr>
    <td rowspan=3>BLE Connect API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td> BLE Connect Status Change Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <!-- Device Orientation -->
  <tr>
    <td> DeviceOrientation</td>
    <td> DeviceOrientation Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <!-- File -->
  <tr>
    <td rowspan=6>File</td>
    <td>File Send API</td>
    <td>POST</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>File Receive API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
   <tr>
    <td>File List API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>File Remove API</td>
    <td>DELETE</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Make Directory API</td>
    <td>POST</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Remove Directory API</td>
    <td>DELETE</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <!-- File Descriptor-->
  <tr>
    <td rowspan=5>File Descriptor</td>
    <td>FileDescriptor Open API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>FileDescriptor Close API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
   <tr>
    <td>FileDescriptor Read API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>FileDescriptor Write API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>FileDescriptor WatchFile Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <!-- Media Player -->
  <tr>
    <td rowspan=16>Media Player</td>
    <td rowspan=2>Media Player Media API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Media Player MediaList API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Media Player Status API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Media Player Play API</td>
    <td>PUT</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>Media Player Stop API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Media Player Pause API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Media Player Resume API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td rowspan=2>Media Player Seek API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td rowspan=2>Media Player Volume API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td rowspan=3>Media Player Mute API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>Media Player Status Change Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <!-- Media Stream Recording -->
  <tr>
    <td rowspan=13>MediaStream Recording</td>
    <td>MediaStream Recording MediaRecorder API</td>
    <td>POST</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>MediaStream Recording Take Photo API</td>
    <td>POST</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>MediaStream Recording Record API</td>
    <td>POST</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>MediaStream Recording Pause API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>MediaStream Recording Resume API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>MediaStream Recording Stop API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>MediaStream Recording MuteTrack API</td>
    <td>PUT</td>
    <td>×</td>
    <td>○</td>
  </tr>
  <tr>
    <td>MediaStream Recording UnmuteTrack API</td>
    <td>PUT</td>
    <td>×</td>
    <td>○</td>
  </tr>
  <tr>
    <td rowspan=2>MediaStream Recording Options API</td>
    <td>GET</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>MediaStream Recording Take a Picture Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>MediaStream Recording Preview Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>MediaStream Recording Status Change Event API</td>
    <td>EVENT</td>
    <td>×</td>
    <td>○</td>
  </tr>
  <!-- Notification -->
  <tr>
    <td rowspan=6>Notification</td>
    <td rowspan=2>Notification API</td>
    <td>POST</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Notification Click Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Notification Show Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>Notification Close Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>Notification Error Event API</td>
    <td>EVENT</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <!-- Phone -->
  <tr>
    <td rowspan=3>Phone</td>
    <td>Phone Call API</td>
    <td>POST</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Phone Setting API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>Phone Connect API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <!-- Proximity -->
  <tr>
    <td rowspan=2>Proximity</td>
    <td>Proximity Device Event API</td>
    <td>EVENT</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>Proximity User Event API</td>
    <td>EVENT</td>
    <td>×</td>
    <td>○</td>
  </tr>
  <!-- Settings -->
  <tr>
    <td rowspan=8>Settings</td>
    <td rowspan=2>Volume Settings API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td rowspan=2>Date Settings API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td rowspan=2>Display Light Settings API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td rowspan=2>Display Sleep Settings API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <!-- Vibration -->
  <tr>
    <td rowspan=2>Vibration</td>
    <td>Vibration Start API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○(iPhoneのみ)</td>
  </tr>
  <tr>
    <td>Vibration Stop API</td>
    <td>DELETE</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <!-- Canvas -->
  <tr>
    <td>Canvas</td>
    <td>Draw Image API</td>
    <td>POST</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <!-- Touch -->
  <tr>
    <td rowspan=6>Touch</td>
    <td>Touch API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Touch Start API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Touch End API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Double Tap API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Touch Move API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Touch Cancel API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <!-- Key Event -->
  <tr>
    <td rowspan=2>Key Event</td>
    <td>Key Down Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Key Up Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
</table>

## 2.独自プロファイル
<table>
  <tr>
    <td>プロファイル名</td>
    <td>API名</td>
    <td>メソッド</td>
    <td>Android</td>
    <td>iOS</td>
  </tr>
  <!-- DriveController -->
  <tr>
    <td rowspan=3>Drive Controller</td>
    <td>Drive Controller Move API</td>
    <td>POST</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Drive Controller Stop API</td>
    <td>DELETE</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Drive Controller Rotate API</td>
    <td>DELETE</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <!-- Sphero -->
  <tr>
    <td rowspan=3>Sphero</td>
    <td>Quaternion Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Locator Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Collision Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
   <!-- Temperature -->

  <tr>
    <td>Temperature</td>
    <td>Temperature API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <!-- Dice -->
  <tr>
    <td rowspan=2>Dice</td>
    <td>Magnetometer Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Dice Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <!-- RemoteController -->
  <tr>
    <td rowspan=2>Remote Controller</td>
    <td>RemoteController Get API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>RemoteController Send API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
    <!-- Light -->
  <tr>
    <td rowspan=4>Light</td>
    <td>Light List Get API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Light On API</td>
    <td>POST</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Light Off API</td>
    <td>DELETE</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Light Status Change API</td>
    <td>PUT</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <!-- TV -->
  <tr>
    <td rowspan=10>TV</td>
    <td>TV Get Power Status API</td>
    <td>GET</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>TV Power On API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>TV Power Off API</td>
    <td>DELETE</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>TV Change Channel API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>TV Change Volume API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>TV Change Broadcast Wave API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>TV Mute On API</td>
    <td>PUT</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>TV Mute Off API</td>
    <td>DELETE</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>TV Get ECHONET Lite Property API</td>
    <td>GET</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>TV Set ECHONET Lite Property API</td>
    <td>PUT</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <!-- Camera -->
  <tr>
    <td rowspan=2>Camera</td>
    <td>Camera Zoom API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>Camera Zoom Diameter API</td>
    <td>GET</td>
    <td>○</td>
    <td>○</td>
  </tr>
<!-- mHealth -->
  <tr>
    <td rowspan=20>mHealth</td>
    <td>setting API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>startGateway API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>stopGateway API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>startService API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>stopService API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>getMeasurements API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>sendMeasurements API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>deleteMeasurements API</td>
    <td>DELETE</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>setServerParameter API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>setMFCPermission API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
    <td>startMFCDetect API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>stopMFCDetect API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>insertMeasurement API</td>
    <td>POST</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>startScanWithFilteringList API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>stopScan API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>getScanResult API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>connectBleDevice API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>disconnectBleDevice API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>getStatus API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>getDBInfo API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
   <!-- Health -->
  <tr>
    <td rowspan=2>Health</td>
    <td>Heart Rate API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>Heart Rate Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td rowspan=6>Human Detect</td>
    <td rowspan=2>Body Detect API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>EVENT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td rowspan="2">Hand Detect API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>EVENT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td rowspan="2">Face Detect API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>EVENT</td>
    <td>○</td>
    <td>×</td>
  </tr>
<!-- OmnidirectionalImage -->
  <tr>
    <td rowspan=3>Omnidirectional Image</td>
    <td>ROI View Start API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>ROI View Stop API</td>
    <td>DELETE</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr>
    <td>ROI View Settings API</td>
    <td>PUT</td>
    <td>○</td>
    <td>○</td>
  </tr>
<!-- PowerMeter -->
  <tr>
    <td rowspan=5>PowerMeter</td>
    <td>PowerMeter Get Power State API</td>
    <td>GET</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>PowerMeter Power On API</td>
    <td>PUT</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>PowerMeter Power Off API</td>
    <td>DELETE</td>
    <td>×</td>
    <td>×</td>
  </tr>
  <tr>
    <td>PowerMeter Get Integrated Power Value API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>PowerMeter Get Instantaneous Power Value API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
 
  <!-- Humidity -->
  <tr>
    <td>Humidity</td>
    <td>Humidity API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <!-- Illuminance -->
  <tr>
    <td>Illuminance</td>
    <td>Illuminance API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
<!-- AirConditione -->
  <tr>
    <td rowspan=14>AirConditioner</td>
    <td>AirConditioner Get Power Status API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Power On API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Power Off API</td>
    <td>DELETE</td>
    <td> ○ </td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Get Operation Power Saving API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Set Operation Power Saving API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Get Operation Mode Setting API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Set Operation Mode Setting API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Get Room Temperature API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Get Temperature Value API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Set Temperature Value API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Get Air Flow Value API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Set Air Flow Value API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Get ECHONET Lite  Property API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td>AirConditioner Set ECHONET Lite Property API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
<tr>
    <td rowspan=8>GPIO</td>
    <td >GPIO Export API</td>
    <td>POST</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td >GPIO Digital API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td >GPIO Digital API</td>
    <td>PUT</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td >GPIO Digital API</td>
    <td>DELETE</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td >GPIO Digital API</td>
    <td>POST</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td >GPIO Analog API</td>
    <td>GET</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td >GPIO Analog API</td>
    <td>POST</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr>
    <td >GPIO Change Event API</td>
    <td>EVENT</td>
    <td>○</td>
    <td>×</td>
  </tr>
</table>
