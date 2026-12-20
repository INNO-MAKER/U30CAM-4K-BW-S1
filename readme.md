# U30CAM-4K-BW-S1

SKU: U30CAM-4K-BW-S1

**Product Status: Active (No EOL plan)**

USB 3.0 monochrome UVC camera module based on the IMX415 sensor, up to 3840x2160 @30fps and 1920x1080 @60fps in MJPG, 122° diagonal field of view, manual focus. Plug and play on Windows, Linux, macOS and Android.

![U30CAM-4K-BW-S1](https://github.com/INNO-MAKER/U30CAM-4K-BW-S1/blob/main/pictures/1.png)

---

## Technical Specification

<table>
  <thead>
    <tr>
      <th align="center">Category</th>
      <th align="center">Item</th>
      <th align="center">Parameter</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="6" align="center" valign="middle">Sensor</td>
      <td>Name</td>
      <td>IMX415</td>
    </tr>
    <tr>
      <td>Size</td>
      <td>1/2.8 Inch</td>
    </tr>
    <tr>
      <td>Resolution</td>
      <td>3840x2160</td>
    </tr>
    <tr>
      <td>Image Color</td>
      <td>Monochrome (Color sensor + ISP processing)</td>
    </tr>
    <tr>
      <td>Shutter type</td>
      <td>Rolling Shutter</td>
    </tr>
    <tr>
      <td>WDR/HDR</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td rowspan="10" align="center" valign="middle">Lens</td>
      <td>Focus Mode</td>
      <td>Manual-Focus</td>
    </tr>
    <tr>
      <td>F(N) /Aperture</td>
      <td>2.0</td>
    </tr>
    <tr>
      <td>Lens Filter</td>
      <td>Without a filter</td>
    </tr>
    <tr>
      <td>Focal Length</td>
      <td>2.25 mm</td>
    </tr>
    <tr>
      <td>TV DISTORTION</td>
      <td>&lt;-6.2%</td>
    </tr>
    <tr>
      <td>CRA</td>
      <td>5.4°</td>
    </tr>
    <tr>
      <td>Lens Diameter</td>
      <td>M12</td>
    </tr>
    <tr>
      <td>Lens Seat Spacing</td>
      <td>20 mm</td>
    </tr>
    <tr>
      <td>FOV-D</td>
      <td>122°</td>
    </tr>
    <tr>
      <td>FOV-H</td>
      <td>100°</td>
    </tr>
    <tr>
      <td rowspan="8" align="center" valign="middle">PCB</td>
      <td>Size</td>
      <td>38x38 mm</td>
    </tr>
    <tr>
      <td>Layers</td>
      <td>4 layers</td>
    </tr>
    <tr>
      <td>Mounting Holes</td>
      <td>4 counts, Diameter 2.2 mm</td>
    </tr>
    <tr>
      <td>Trigger</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Strobe Flash</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Night vision</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Microphone</td>
      <td>None</td>
    </tr>
    <tr>
      <td>ESD/EMI</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td rowspan="2" align="center" valign="middle">Interfaces</td>
      <td>Communication Interface</td>
      <td>USB 3.0 High-Speed</td>
    </tr>
    <tr>
      <td>Cable Length</td>
      <td>1 m</td>
    </tr>
    <tr>
      <td rowspan="8" align="center" valign="middle">Software</td>
      <td>Device Name</td>
      <td>Innomaker-U30CAM-4K-BW-S1</td>
    </tr>
    <tr>
      <td>VID/PID</td>
      <td>0x0BDA/0x5884</td>
    </tr>
    <tr>
      <td>Communication Standard</td>
      <td>UVC 1.0.0</td>
    </tr>
    <tr>
      <td>Supported format</td>
      <td>YUY2, MJPG</td>
    </tr>
    <tr>
      <td>Supported Resolution/Max Frame rate</td>
      <td>MJPG:<br>3840x2160 @30fps<br>2688x1944 @30fps<br>2592x1944 @30fps<br>2560x1440 @30fps<br>1920x1080 @60fps<br>1280x720 @60fps<br>960x540 @60fps<br>800x600 @60fps<br>640x480 @60fps<br>640x360 @60fps<br>YUYV:<br>3840x2160 @15fps<br>2688x1944 @20fps<br>2592x1944 @20fps<br>2560x1440 @30fps<br>1920x1080 @30fps<br>1280x720 @60fps<br>960x540 @60fps<br>800x600 @60fps<br>640x480 @60fps<br>640x360 @60fps</td>
    </tr>
    <tr>
      <td>Auto Parameters</td>
      <td>White Balance<br>Exposure</td>
    </tr>
    <tr>
      <td>Controllable Parameters</td>
      <td>Brightness, Contrast, Hue, Saturation, Sharpness, Gamma, White Balance, Backlight Comp, Gain, Exposure, PowerLine Frequency, Low Light Compensation</td>
    </tr>
    <tr>
      <td>Support System</td>
      <td>Windows, Linux, macOS, Android</td>
    </tr>
  </tbody>
</table>

---

## Supplementary Notes and Open Issues

- Known limits: None
- Known Issues: None
- Note: The sensor is the color version of the IMX415. Monochrome output is achieved via on-board ISP processing — it is not a native monochrome sensor. Working without an IR-cut filter, it offers higher NIR sensitivity and suits low-light surveillance and machine-vision applications.

---

## Related Repositories

| Resource | Link |
| :---: | :---: |
| Software | [UVC-Camera-Software](https://github.com/INNO-MAKER/UVC-Camera-Software) — how to use UVC cameras on different platforms |
| Troubleshooting | [UVC-Camera-Trouble-Shoot](https://github.com/INNO-MAKER/UVC-Camera-Trouble-Shoot) — common UVC camera issues and troubleshooting |
| Accessories | [UVC-Camera-Accessories](https://github.com/INNO-MAKER/UVC-Camera-Accessories) — cables, connectors and other accessories |
| Selection Guide | [UVC-Camera-Models](https://github.com/INNO-MAKER/UVC-Camera-Models) — choose by interface, resolution, frame rate, focus type, WDR/HDR and low-light performance |

---

## Contact Us

| Channel | Contact |
| :---: | :---: |
| Web | [www.inno-maker.com](https://www.inno-maker.com) |
| Sales | `sales@inno-maker.com` |
| Support | `support@inno-maker.com` |

<br>

<p align="center">
  <a href="https://github.com/INNO-MAKER/Buy-From-Amazon"><img src="https://img.shields.io/badge/Shop%20on-Amazon-FF9900?style=for-the-badge" alt="Shop on Amazon"></a>
  &nbsp;&nbsp;
  <a href="https://www.inno-maker.com"><img src="https://img.shields.io/badge/Shop%20on-INNOMAKER-FF9900?style=for-the-badge" alt="Shop on INNOMAKER"></a>
</p>
