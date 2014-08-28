This command reference is for all boards of design revision C through E.

## Command Format
The general form for commands follows:

`COMMAND [--KEY1=VALUE1] [--KEY2=VALUE2] …`

Where the contents of brackets ([ ]) are optional for some commands.

NOTE: All commands and parameters are sent as character arrays (not C-STRING as they are not null terminated). Boolean, integer etc refers to the logical meaning and not the literal data representation.

## Calibration Commands
* `SYSTEM_CAL`
 * **Description**: Causes the TekDAQC to perform an offset calibration followed by a gain calibration. This includes only circuitry within the ADC chip and its voltage reference for gain, and the full analog input path for offset.
 * **Parameters**:
    * None
* `SYSTEM_GCAL`
 * **Description**: Causes the TekDAQC  to perform a gain calibration. This includes the full input path of the board. Note that this command does not store the result anywhere. It must be pulled from the board via the `READ_SYSTEM_GCAL` command and written into the table later.
 * **Parameters**:
    * `INPUT`
      * **Description**: Single input specifying the analog input to sample for the calibration. This input must have a >80% full scale range signal applied.
       * **Type**: Integer
       * **Required**: Yes
    * `BUFFER`
      * **Description**: Flag indicating if the calibration should be performed with the input buffer enabled.
       * **Type**: Boolean (`TRUE` or `FALSE`)
       * **Required**: No
       * **Default**: `TRUE`
    * `RATE`
      * **Description**: The sample rate to perform the calibration for. This must match one of the rates which the board supports or the default will be used.
       * **Type**: Decimal
       * **Required**: No
       * **Default**: 30,000
    * `GAIN`
      * **Description**: The Programmable Gain Amplifier (PGA) setting to perform the calibration for. This must match one of the gains which the board supports or the default will be used.
       * **Type**: Integer
       * **Required**: No
       * **Default**: 1
* `READ_SELF_GCAL`
 * **Description**: Retrieves the current value of the self gain calibration register for the provided parameters.
 * **Parameters**:
    * `BUFFER`
      * **Description**: Flag indicating the buffer setting to retrieve the calibration for.
       * **Type**: Boolean (`TRUE` or `FALSE`)
       * **Required**: No
       * **Default**: `TRUE`
    * `RATE`
      * **Description**: The sample rate to retrieve the calibration for. This must match one of the rates which the board supports or the default will be used.
       * **Type**: Decimal
       * **Required**: No
       * **Default**: 30,000
    * `GAIN`
      * **Description**: The Programmable Gain Amplifier (PGA) setting to retrieve the calibration for. This must match one of the gains which the board supports or the default will be used.
       * **Type**: Integer
       * **Required**: No
       * **Default**: 1
* `READ_SYSTEM_GCAL`
 * **Description**: Retrieves the current value of the gain calibration register of the ADS1256 ADC.
 * **Parameters**:
    * None
* `GET_CALIBRATION_STATUS`
 * **Description**: Retrieves the current status of the Tekdaqc's calibration. The calibration is either valid or invalid. The calibration is considered valid unless it either:
  **a)** Has not been written, or
  **b)** The board has observed a temperature during operation which has been deemed extreme enough to potentially alter the calibration.
 * **Parameters**:
    * None
* `ENTER_CALIBRATION_MODE`
 * **Description**: Instructs the Tekdaqc to enter it's calibration mode, allowing data to be written to the calibration table. Note that this command must be used with care as it will erase the entire contents of the calibration table, requiring a complete table to be re-written in order to have a valid calibration again.
 * **Parameters**:
    * None
* `WRITE_CALIBRATION_MIN_TEMP`
 * **Description**: Writes the lower temperature bound of the calibration data into the calibration table. Note that the Tekdaqc must be in calibration mode in order for this command to succeed.
 * **Parameters**: 
   * `TEMPERATURE`
     * **Description**: The floating point temperature for the lower bound of the calibration table in Degrees Celsius.
      * **Type**: Float
      * **Required**: Yes
* `WRITE_CALIBRATION_MAX_TEMP`
 * **Description**: Writes the upper temperature bound of the calibration data into the calibration table. Note that the Tekdaqc must be in calibration mode in order for this command to succeed.
 * **Parameters**: 
   * `TEMPERATURE`
     * **Description**: The floating point temperature for the upper bound of the calibration table in Degrees Celsius.
      * **Type**: Float
      * **Required**: Yes
* `WRITE_CALIBRATION_DELTA_TEMP`
 * **Description**: Writes the temperature step of the calibration data into the calibration table. Note that the Tekdaqc must be in calibration mode in order for this command to succeed.
 * **Parameters**: 
   * `TEMPERATURE`
     * **Description**: The floating point temperature step of the calibration table in Degrees Celsius.
      * **Type**: Float
      * **Required**: Yes
* `WRITE_GAIN_CALIBRATION_VALUE`
 * **Description**: Writes a gain calibration value to the calibration table at the correct location for the specified parameters. Note that the Tekdaqc must be in calibration mode in order for this command to succeed.
 * **Parameters**:
     * `VALUE`
       * **Description**: The calibration value to write.
        * **Type**: Integer (32 bit maximum, can be represented in any base up to 35)
        * **Required**: Yes
     * `BUFFER`
       * **Description**: Flag indicating state of the ADC’s internal buffer this value is for.
        * **Type**: Boolean (`ON` or `OFF`)
        * **Required**: Yes
     * `RATE`
       * **Description**: The sample rate value is for. 
        * **Type**: Decimal
        * **Required**: Yes
     * `GAIN`
       * **Description**: The Programmable Gain Amplifier (PGA) gain setting this value is for.
        * **Type**: Integer
        * **Required**: Yes
     * `SCALE`
       * **Description**: The voltage scale this value is for. Valid entries are `ANALOG_SCALE_5V` and `ANAlOG_SCALE_400V`
        * **Type**: String
        * **Required**: Yes
      * `TEMPERATURE`
        * **Description**: The floating point temperature this value is for in Degrees Celsius.
        * **Type**: Float
        * **Required**: Yes
* `WRITE_CALIBRATION_VALID`
 * **Description**: Instructs the Tekdaqc to mark the calibration table as valid. Note that the Tekdaqc must be in calibration mode in order for this command to succeed.
 * **Parameters**:
    * None
* `EXIT_CALIBRATION_MODE`
 * **Description**: Instructs the Tekdaqc to exit calibration mode, locking the calibration table to prevent accidental modification.
 * **Parameters**:
    * None

## General Commands
* `DISCONNECT`
 * **Description**: Disconnects from the active connection and frees the board for a new connection.
 * **Parameters**: None.
* `REBOOT`
 * **Description**: Disconnects from the active connection and reboots the board.
 * **Parameters**: None.
* `UPGRADE`
 * **Description**: Initiates the board firmwares auto-upgrade process.
 * **Parameters**: None.
* `IDENTIFY`
 * **Description**: Causes the board to return a list of information describing the details and capabilities of the board. This information is the same as what is returned when a locator discovery packet is sent out.
 * **Parameters**: None.
* `SAMPLE`
 * **Description**: Samples all currently added analog or digital, input or output channels added to the board, with their configured parameters.
 * **Parameters**: 
   * `NUMBER`
     * **Description**: The number of samples to take. 0 means continuous sampling.
      * **Type**: Integer
      * **Required**: No
      * **Default**: 0
* `HALT`
 * **Description**: Halt whichever operation is currently in progress. If no operations are in progress, this command is silently ignored.
 * **Parameters**: None.
* `SET_RTC`
 * **Description**: Sets the TekDAQC's real time clock to the specified value.
 * **Parameters**: 
    * `VALUE`
      * **Description**: The value to set the clock to.
       * **Type**: Integer
       * **Required**: Yes
* `CLEAR_USER_MAC`
  * **Description**: Clears the Tekdaqc's user MAC address, reverting to the factory value.
  * **Parameters**: None.
* `SET_USER_MAC`
  * **Description**: Sets the Tekdaqc's user MAC address to the specified value.
  * **Parameters**:
     * `VALUE`
      * **Description**: The value to set the user MAC address to. Sent as a string representing a Base16 number.
       * **Type**: String
       * **Required**: Yes
* `SET_STATIC_IP`
  * **Description**: Sets the Tekdaqc's static IP address to the specified value.
  * **Parameters**:
     * `VALUE`
      * **Description**: The value to set the static IP address to. Sent as a string representing the IP address.
       * **Type**: String
       * **Required**: Yes
* `NONE`
 * **Description**: Does nothing. Executed by the TekDAQC as a default if there are errors in the command string.
 * **Parameters**: None.

## Analog Input Commands

* `LIST_ANALOG_INPUTS`
 * **Description**: Lists the analog inputs which are presently added to this board.
 * **Parameters**:
   * None
* `READ_ADC_REGISTERS`
 * **Description**: Queries the ADC for its register values and reports them back over the Telnet connection.
 * **Parameters**: None.
* `READ_ANALOG_INPUT`
 * **Description**: Samples the specified analog input(s) with the specified settings for the specified number of samples. If the specified input has been added and the optional parameters below are not specified, then the input’s settings are used in place of the defaults below. If these have not been specified, the below defaults will be used.
 * **Parameters**:
   * `INPUT`
      * **Description**: List, range or `ALL` specifying the analog input to sample.
       * **Type**: Integer, comma separated integer list, integer range (i.e. `1-4`) or `ALL`
       * **Required**: Yes
    * `NUMBER`
      * **Description**: The number of samples to take. 0 means continuous sampling.
       * **Type**: Integer
       * **Required**: No
       * **Default**: 0
* `ADD_ANALOG_INPUT`
 * **Description**: Adds a new analog input to the TekDAQC, optionally with specified sampling settings.
 * **Parameters**:
     * `INPUT`
       * **Description**: The physical analog input of the board to use. 
        * **Type**: Integer
        * **Required**: Yes
     * `BUFFER`
       * **Description**: Flag indicating if the ADC’s internal buffer should be enabled when sampling this channel.
        * **Type**: Boolean (`ON` or `OFF`)
        * **Required**: No
        * **Default**: `ON`
     * `RATE`
       * **Description**: The sample rate which the board’s ADC should run at.This must match one of the rates which the board supports or the default will be used. 
        * **Type**: Decimal
        * **Required**: No
        * **Default**: 30,000
     * `GAIN`
       * **Description**: The Programmable Gain Amplifier (PGA) gain setting to use. This must match one of the gains which the board supports or the default will be used.
        * **Type**: Integer
        * **Required**: No
        * **Default**: 1
     * `NAME`
       * **Description**: A descriptive name to add to this analog input. This name will optionally be displayed when reading out data and always displayed when printing diagnostic information.
        * **Type**: String
        * **Required**: No
        * **Default**: “None”
* `REMOVE_ANALOG_INPUT`
 * **Description**: Removes an existing analog input from the TekDAQC.
 * **Parameters**:
    * `INPUT`
      * **Description**: List, range or `ALL` specifying the analog input to sample.
       * **Type**: Integer, comma separated integer list, integer range (i.e. `1-4`) or `ALL`
       * **Required**: Yes
* `CHECK_ANALOG_INPUT`
 * **NOTE** This command is currently not implemented.
 * **Description**: Checks the specified analog input for short circuit conditions and open circuit conditions.
 * **Parameters**:
    * `INPUT`
      * **Description**: List, range or `ALL` specifying the analog input to sample.
       * **Type**: Integer, comma separated integer list, integer range (i.e. `1-4`) or `ALL`
       * **Required**: Yes
* `SET_ANALOG_INPUT_SCALE`
 * **Description**: Sets the current operating voltage scale of the Tekdaqc. For accurate measurements to be taken, this must correspond to the correct jumper setting on the board. 
 * **Parameters**:
     * `SCALE`
       * **Description**: The voltage scale this value is for. Valid entries are `ANALOG_SCALE_5V` and `ANAlOG_SCALE_400V`
        * **Type**: String
        * **Required**: Yes
* `GET_ANALOG_INPUT_SCALE`
 * **Description**: Retrieves the current operating voltage scale of the Tekdaqc. For accurate measurements to be taken, this must correspond to the correct jumper setting on the board. 
 * **Parameters**:
     * None

## Digital Input Commands

* `LIST_DIGITAL_INPUTS`
 * **Description**: Lists the digital inputs which are presently added to this board.
 * **Parameters**:
   * None
* `READ_DIGITAL_INPUT`
 * **Description**: Samples the specified digital input(s) with the specified settings for the specified number of samples.
 * **Parameters**:
    * `INPUT`
      * **Description**: List, range or `ALL` specifying the analog input to sample.
       * **Type**: Integer, comma separated integer list, integer range (i.e. `1-4`) or `ALL`
       * **Required**: Yes
    * `NUMBER`
      * **Description**: The number of samples to take. 0 means continuous sampling.
       * **Type**: Integer
       * **Required**: No
       * **Default**: 0
* `ADD_DIGITAL_INPUT`
 * **Description**: Adds a new digital input to the TekDAQC.
 * **Parameters**:
    * `INPUT`
      * **Description**: The physical digital input of the board to use. 
       * **Type**: Integer
       * **Required**: Yes
    * `NAME`
      * **Description**: A descriptive name to add to this analog input. This name will optionally be displayed when reading out data and always displayed when printing diagnostic information.
       * **Type**: String
       * **Required**: No
       * **Default**: “None”
* `REMOVE_DIGITAL_INPUT`
 * **Description**: Removes an existing analog input from the TekDAQC.
 * **Parameters**:
    * `INPUT`
      * **Description**: List, range or `ALL` specifying the analog input to sample.
       * **Type**: Integer, comma separated integer list, integer range (i.e. `1-4`) or `ALL`
       * **Required**: Yes

## Digital Output Commands

* `LIST_DIGITAL_OUTPUTS`
 * **Description**: Lists the digital outputs which are presently added to this board.
 * **Parameters**:
   * None
* `SET_DIGITAL_OUTPUT`
 * **Description**: Sets the current state of a digital output of the TekDAQC.
 * **Parameters**:
    * `OUTPUT`
      * **Description**: The physical digital output of the board to use. 
       * **Type**: Integer
       * **Required**: Yes
    * `STATE`
      * **Description**: The state to set the digital output to.
       * **Type**: Boolean (`ON`/`OFF` or `TRUE`/`FALSE`)
       * **Required**: Yes
* `READ_DIGITAL_OUTPUT`
 * **Description**: Reads state of a digital output of the TekDAQC.
 * **Parameters**:
    * `OUTPUT`
      * **Description**: The physical digital output of the board to use. 
       * **Type**: Integer
       * **Required**: Yes
    * `NUMBER`
      * **Description**: The number of samples to take. 0 means continuous sampling.
       * **Type**: Integer
       * **Required**: No
       * **Default**: 0
* `ADD_DIGITAL_OUTPUT`
 * **Description**: Adds a new digital output to the TekDAQC.
 * **Parameters**:
    * `OUTPUT`
      * **Description**: The physical digital output of the board to use. 
       * **Type**: Integer
       * **Required**: Yes
    * `NAME`
      * **Description**: A descriptive name to add to this analog input. This name will optionally be displayed when reading out data and always displayed when printing diagnostic information.
       * **Type**: String
       * **Required**: No
       * **Default**: “None”
* `REMOVE_DIGITAL_OUTPUT`
 * **Description**: Removes an existing digital output from the TekDAQC.
 * **Parameters**:
    * `OUTPUT`
      * **Description**: List, range or `ALL` specifying the analog input to sample.
       * **Type**: Integer, comma separated integer list, integer range (i.e. `1-4`) or `ALL`
       * **Required**: Yes
* `CLEAR_DIGITAL_OUTPUT_FAULT`
 * **Description**: Removes any fault conditions from a digital output of the TekDAQC. Note that this only clears the software flags. If the physical fault persists, the flag will be raised again.
 * **Parameters**:
    * `OUTPUT`
      * **Description**: List, range or `ALL` specifying the analog input to sample.
       * **Type**: Integer, comma separated integer list, integer range (i.e. `1-4`) or `ALL`
       * **Required**: Yes