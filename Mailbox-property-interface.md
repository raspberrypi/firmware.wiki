* The mailbox interface has 28 bits available for the value.
* All u32 values are in host CPU endian order.
* The response overwrites the request.

Mailbox messages:
 * Request message: 24 bits (MSB) buffer address, 4 bits (LSB) request code
   * Request codes:
     * 0x0: process request
     * All other values reserved

 * Response message: 24 bits (MSB) buffer address, 4 bits (LSB) response code
   * Response codes:
     * 0x0: request successful
     * 0x1: invalid buffer size (less than 8 bytes, which is the minimum for an empty response)
     * 0x2: error parsing request buffer (partial response)
     * 0x3: buffer too small for response (partial response)
     * All other values reserved

Buffer contents:
 * u32: buffer size in bytes (including this header value and the end tag)
 * u8...: sequence of concatenated tags
 * u32: 0x0 (end tag)

Tag format:
 * u32: tag identifier
 * u32: length
 * u8...: value

## Tags

### VideoCore
#### Get firmware revision
 * ID: 0x00000001
 * Length: 0 (in request), 4 (in response)
 * Value:
   * u32: firmware revision

### Hardware
#### Get board model
 * ID: 0x00010001
 * Length: 0 (in request), 4 (in response)
 * Value:
   * u32: board model

#### Get board revision
 * ID: 0x00010002
 * Length: 0 (in request), 4 (in response)
 * Value:
   * u32: board revision

### Power 
Device IDs:
 * 0x00000000: SD Card
 * 0x00000003: USB HCD

#### Get power state
 * ID: 0x00020001
 * Length: 4 (in request), 8 (in response)
 * Value:
   * u32: device id
   * u32: state (0x0 off, 0x1 on)
Response indicates current state

#### Set power state
  * ID: 0x00020002
  * Length: 8 (in request), 8 (in response)
  * Value:
    * u32: device id
    * u32: state (0x0 off, 0x1 on)
Response indicates new state

