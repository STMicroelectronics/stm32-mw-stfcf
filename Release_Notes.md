


# Release Notes for STFCF SW Pack


# Purpose

STM32Cube enables developers to achieve design success. With a comprehensive suite of professional development tools and embedded software components, STM32Cube allows developers to differentiate products, streamline design cycles, and reduce costs. STM32Cube ecosystem supports all design steps, including selection, configuration, development, debugging, programming, and monitoring.

The STM32Cube embedded software offer provides ready-to-use software components that can be added to a project. It includes STM32 peripheral driver APIs with two levels of abstraction, middleware, board drivers, and examples. There are several distribution channels, including the STM32CubeMX2 tool, the ST website, and GitHub. All embedded software comes with enhanced online documentation, with flowcharts and user sequences.

More  documentation is available at [STFCF SW Pack documentation](https://stm32cubedocs-dev.st.com/stm32cube-docs/mw-stfcf/latest/en/index.html).

# Update History

<label for="collapse-section5" aria-hidden="true">__3.0.1 / 12-Nov-2026__</label>
<div>

## Main Changes

- Fix the loss of the HAL handle when the microcontroller (MCU) resets during a swap operation by MCUboot in the Root of Trust context.
- Fix the multipart issue on CCM in the Mbed TLS Alt HAL.
- Fix the static optimization configuration for ECDSA and ECDH in the Mbed TLS Alt STCryptoLib.
- Fix the compilation issue in the KWE PSA driver.
- Enhance error handling.

## Contents

- ST implementations (HAL and STCryptoLib) for MbedTLS alternative interfaces covering large cryptographic algorithms.
- Key Wrap Engine drivers enabling secure cryptographic operations on STM32 hardware accelerators using symmetric and asymmetric wrapped keys.
- Ready to use configuration files.

## Known Limitations

- None.

## Development Toolchains and Compilers

- IAR Embedded Workbench for ARM (EWARM) toolchain V9.60.3 + ST-LINK
- MDK-ARM Keil uVision V5.42
- STM32CubeIDE for Visual Studio Code (GCC13 compiler)

## Supported devices and boards

- STM32C5 series.
- STM32G5 series.
- STM32H7P series.
- STM32V8 series.

## Backward Compatibility

- Fully compatible with previous version.

## Dependencies

- MbedTLS SW Pack V2.0.0
- STCryptoLib SW Pack V2.0.0
- STM32C5xx HAL Drivers V2.0.0
- STM32G5xx HAL Drivers V2.0.0
- STM32H7Pxx HAL Drivers V2.0.0
- STM32V8xx HAL Drivers V2.0.0
- STM32CubeMX2 V1.2.0

</div>

<label for="collapse-section4" aria-hidden="true">__3.0.0 / 25-Sep-2026__</label>
<div>

## Main Changes

- Add SW resources management.

## Contents

- ST implementations (HAL and STCryptoLib) for MbedTLS alternative interfaces covering large cryptographic algorithms.
- Key Wrap Engine drivers enabling secure cryptographic operations on STM32 hardware accelerators using symmetric and asymmetric wrapped keys.
- Ready to use configuration files.

## Known Limitations

- None.

## Development Toolchains and Compilers

- IAR Embedded Workbench for ARM (EWARM) toolchain V9.60.3 + ST-LINK
- MDK-ARM Keil uVision V5.42
- STM32CubeIDE for Visual Studio Code (GCC13 compiler)

## Supported devices and boards

- STM32C5 series.
- STM32V8 series.

## Backward Compatibility

- Fully compatible with previous version.

## Dependencies

- MbedTLS SW Pack V2.0.0
- STCryptoLib SW Pack V2.0.0
- STM32C5xx HAL Drivers V2.0.0
- STM32CubeMX2 V1.0.1

</div>

<label for="collapse-section3" aria-hidden="true">__2.1.1 / 03-July-2026__</label>
<div>

## Main Changes

- Enhance helpers description.

## Contents

- ST implementations (HAL and STCryptoLib) for MbedTLS alternative interfaces covering large cryptographic algorithms.
- Key Wrap Engine drivers enabling secure cryptographic operations on STM32 hardware accelerators using symmetric and asymmetric wrapped keys.
- Ready to use configuration files.

## Known Limitations

- None.

## Development Toolchains and Compilers

- IAR Embedded Workbench for ARM (EWARM) toolchain V9.60.3 + ST-LINK
- MDK-ARM Keil uVision V5.42
- STM32CubeIDE for Visual Studio Code (GCC13 compiler)

## Supported devices and boards

- STM32C5 series.
- STM32V8 series.

## Backward Compatibility

- Fully compatible with previous version.

## Dependencies

- MbedTLS SW Pack V2.0.0
- STCryptoLib SW Pack V2.0.0
- STM32C5xx HAL Drivers V2.0.0
- STM32CubeMX2 V1.0.1

</div>

<label for="collapse-section2" aria-hidden="true">__2.1.0 / 05-June-2026__</label>
<div>

## Main Changes

- Miscellaneous update of .config files.

## Contents

- ST implementations (HAL and STCryptoLib) for MbedTLS alternative interfaces covering large cryptographic algorithms.
- Key Wrap Engine drivers enabling secure cryptographic operations on STM32 hardware accelerators using symmetric and asymmetric wrapped keys.
- Ready to use configuration files.

## Known Limitations

- None.

## Development Toolchains and Compilers

- IAR Embedded Workbench for ARM (EWARM) toolchain V9.60.3 + ST-LINK
- MDK-ARM Keil uVision V5.42
- STM32CubeIDE for Visual Studio Code (GCC13 compiler)

## Supported devices and boards

- STM32C5 series.

## Backward Compatibility

- Fully compatible with previous version.

## Dependencies

- MbedTLS SW Pack V2.0.0
- STCryptoLib SW Pack V2.0.0
- STM32C5xx HAL Drivers V2.0.0
- STM32CubeMX2 V1.0.1

</div>

<label for="collapse-section1" aria-hidden="true">__2.0.0 / 13-March-2026__</label>
<div>

## Main Changes

- First official release of STFCF (STM32 Flexible Crypto Framework) SW Pack.

## Contents

- ST implementations (HAL and STCryptoLib) for MbedTLS alternative interfaces covering large cryptographic algorithms.
- Key Wrap Engine drivers enabling secure cryptographic operations on STM32 hardware accelerators using symmetric and asymmetric wrapped keys.
- Ready to use configuration files.

## Known Limitations

- None.

## Development Toolchains and Compilers

- IAR Embedded Workbench for ARM (EWARM) toolchain V9.60.3 + ST-LINK
- MDK-ARM Keil uVision V5.42
- STM32CubeIDE for Visual Studio Code (GCC13 compiler)

## Supported devices and boards

- STM32C5 series.

## Backward Compatibility

- None.

## Dependencies

- MbedTLS SW Pack V2.0.0
- STCryptoLib SW Pack V2.0.0
- STM32C5xx HAL Drivers V2.0.0

</div>



For complete documentation on **STM32 Microcontrollers**,
visit: [http://www.st.com/STM32](http://www.st.com/STM32)

<abbr title="Based on template cx566953 version 2.1">Info</abbr>
