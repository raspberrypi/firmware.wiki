* The response overwrites the request, suggested implementation is to build a response and then memcpy it.
  * The callee is not allowed to return a different buffer address, this allows the caller to make independent asynchronous requests.
* The buffer itself is 256-byte aligned as the lower bits are assumed to be 0x00.
* All u64/u32/u16 values are in host CPU endian order.
* Unknown tags are ignored (there won't be a matching tag in the response).
* Response may include unsolicited tags.
* Response tag lengths may be longer than expected if additional information is provided in a future format.
  * Incompatible changes require a new tag.

Mailbox messages:
 * The mailbox interface has 28 bits (MSB) available for the value and 4 bits (LSB) for the channel.
   * Channel 8: Request from ARM for response by VC
   * Channel 9: Request from VC for response by ARM

 * Request message: 24 bits (MSB) buffer address, 4 bits (LSB) request code
   * Request codes:
     * 0x0: process request
     * All other values reserved

 * Response message: 24 bits (MSB) buffer address, 4 bits (LSB) response code
   * Response codes:
     * 0x0: request successful
     * 0x1: unsupported request code or invalid buffer size (less than 8 bytes, which is the minimum for an empty response)
     * 0x2: error parsing request buffer (partial response)
     * 0x3: buffer too small for response (partial response)
     * All other values reserved

Buffer contents:
 * u32: buffer size in bytes (including this header value and the end tag)
 * u8...: sequence of concatenated tags
 * u32: 0x0 (end tag)

Tag format:
 * u32: tag identifier
 * u32: length in bytes
 * u8...: value

Tag value is padded at the end to make it aligned to 32 bits.

## Tags (ARM to VC)

### VideoCore
#### Get firmware revision
 * Tag: 0x00000001
 * Request:
   * Length: 0
 * Response:
   * Length: 4
   * Value:
     * u32: firmware revision

### Hardware
#### Get board model
 * Tag: 0x00010001
 * Request:
   * Length: 0
 * Response:
   * Length: 4
   * Value:
     * u32: board model

#### Get board revision
 * Tag: 0x00010002
 * Request:
   * Length: 0
 * Response:
   * Length: 4
   * Value:
     * u32: board revision

#### Get board MAC address
 * Tag: 0x00010003
 * Request:
   * Length: 0
 * Response:
   * Length: 6
   * Value:
     * u8...: MAC address in network byte order

#### Get board serial
 * Tag: 0x00010004
 * Request:
   * Length: 0
 * Response:
   * Length: 8
   * Value:
     * u64: board serial

### Config
#### Get command line
 * Tag: 0x00040001
 * Request:
   * Length: 0
 * Response:
   * Length: variable
   * Value:
     * u8...: ASCII command line string

Caller should not assume the string is null terminated.

### Power 
Unique device IDs:
 * 0x00000000: SD Card
 * 0x00000003: USB HCD

#### Get power state
 * Tag: 0x00020001
 * Request:
   * Length: 4
   * Value:
     * u32: device id
 * Response:
   * Length: 8
   * Value:
     * u32: device id
     * u32: state (0x0 off, 0x1 on, 0x2 device does not exist)

Response indicates current state.

#### Get timing
 * Tag: 0x00020002
 * Request:
   * Length: 4
   * Value:
     * u32: device id
 * Response:
   * Length: 8
   * Value:
     * u32: device id
     * u32: enable wait time in microseconds

Response indicates wait time required after turning a device on before power is stable.

#### Set power state
 * Tag: 0x00028001
 * Request:
   * Length: 8
   * Value:
     * u32: device id
     * u32: state (0x0 off, 0x1 on without waiting, 0x2 on with wait)
 * Response:
   * Length: 8
   * Value:
     * u32: device id
     * u32: state (0x0 failed, 0x1 ok, 0x2 device does not exist)

Response indicates new state, with/without waiting for the power to become stable.

### Clocks
Unique clock IDs:
 * 0x000000001: EMMC
 * 0x000000002: UART
 * 0x000000003: ARM
 * 0x000000004: CORE
 * 0x000000005: V3D
 * 0x000000006: H264
 * 0x000000007: ISP

#### Get clock state
 * Tag: 0x00030001
 * Request:
   * Length: 4
   * Value:
     * u32: clock id
 * Response:
   * Length: 8
   * Value:
     * u32: clock id
     * u32: state (0x0 off, 0x1 on)

#### Set clock state
 * Tag: 0x00038001
 * Request:
   * Length: 8
   * Value:
     * u32: clock id
     * u32: state (as above)
 * Response:
   * Length: 8
   * Value:
     * u32: clock id
     * u32: state (as above)

#### Get clock rate
 * Tag: 0x00030002
 * Request:
   * Length: 4
   * Value:
     * u32: clock id
 * Response:
   * Length: 8
   * Value:
     * u32: clock id
     * u32: rate (in Hz)

Next enable rate should be returned even if the clock is not running.

#### Set clock rate
 * Tag: 0x00038002
 * Request:
   * Length: 8
   * Value:
     * u32: clock id
     * u32: rate (in Hz)
 * Response:
   * Length: 8
   * Value:
     * u32: clock id
     * u32: rate (in Hz)

Next enable rate should be returned even if the clock is not running.

### Frame Buffer
All tags in the request are expected to be processed in one operation.
For example:
 1. The current values/defaults are loaded into a temporary struct
 2. The tags are used to overwrite some or all of the values
 3. Validation occurs
 4. The changes are applied and responses based on the requested tags are written to the buffer

#### Set buffer alignment
 * Tag: 0x00048001
 * Request:
   * Length: 4
   * Value:
     * u32: alignment in bytes
 * Response:
   * Length: 4
   * Value:
     * u32: alignment in bytes

The response may not be the same as the request so it must be checked.

#### Get buffer
 * Tag: 0x00040002
 * Request:
   * Length: 0
 * Response:
   * Length: 12
   * Value:
     * u32: buffer base address in bytes
     * u32: buffer limit in bytes (usable)
     * u32: buffer size in bytes (allocated)

The allocated buffer may be larger than the usable size. The caller should not access beyond the usable size.

#### Set buffer
 * Tag: 0x00048002
 * Request:
   * Length: 12
   * Value:
     * u32: buffer base in bytes (if 0, caller can support a new buffer base address)
     * u32: buffer limit in bytes (usable)
     * u32: buffer size in bytes (allocated)
 * Response:
   * Length: 12
   * Value:
     * u32: buffer base address in bytes
     * u32: buffer limit in bytes (usable)
     * u32: buffer size in bytes (allocated)

The response may not be the same as the request so it must be checked. If the change is unsupported then the old values will be returned. It is possible to increase the buffer size without changing the width/height/depth, so that it can be preallocated before changing the limit. Setting the size to 0 deallocates it. May return the previous values (if already allocated) or all zeros for unsupported.

#### Get physical width/height
 * Tag: 0x00040003
 * Request:
   * Length: 0
 * Response:
   * Length: 8
   * Value:
     * u32: width in pixels
     * u32: height in pixels

#### Test physical width/height
 * Tag: 0x00044003
 * Request:
   * Length: 8
   * Value:
     * u32: width in pixels
     * u32: height in pixels
 * Response:
   * Length: 8
   * Value:
     * u32: width in pixels
     * u32: height in pixels

Response is the same as the request (or modified), to indicate if this configuration is supported (in combination with all the other settings). Does not modify the current hardware or frame buffer state.

#### Set physical width/height
 * Tag: 0x00048003
 * Request:
   * Length: 8
   * Value:
     * u32: width in pixels
     * u32: height in pixels
 * Response:
   * Length: 8
   * Value:
     * u32: width in pixels
     * u32: height in pixels

The response may not be the same as the request so it must be checked. May be the previous width/height or 0 for unsupported.

#### Get virtual width/height
 * Tag: 0x00040004
 * Request:
   * Length: 0
 * Response:
   * Length: 8
   * Value:
     * u32: width in pixels
     * u32: height in pixels

#### Test virtual width/height
 * Tag: 0x00044004
 * Request:
   * Length: 8
   * Value:
     * u32: width in pixels
     * u32: height in pixels
 * Response:
   * Length: 8
   * Value:
     * u32: width in pixels
     * u32: height in pixels

Response is the same as the request (or modified), to indicate if this configuration is supported (in combination with all the other settings). Does not modify the current hardware or frame buffer state.

#### Set virtual width/height
 * Tag: 0x00048004
 * Request:
   * Length: 8
   * Value:
     * u32: width in pixels
     * u32: height in pixels
 * Response:
   * Length: 8
   * Value:
     * u32: width in pixels
     * u32: height in pixels

The response may not be the same as the request so it must be checked. May be the previous width/height or 0 for unsupported.

#### Get depth
 * Tag: 0x00040005
 * Request:
   * Length: 0
 * Response:
   * Length: 4
   * Value:
     * u32: bits per pixel

#### Test virtual depth
 * Tag: 0x00044005
 * Request:
   * Length: 8
   * Value:
     * u32: width in pixels
     * u32: height in pixels
 * Response:
   * Length: 8
   * Value:
     * u32: width in pixels
     * u32: height in pixels

Response is the same as the request (or modified), to indicate if this configuration is supported (in combination with all the other settings). Does not modify the current hardware or frame buffer state.

#### Set depth
 * Tag: 0x00048005
 * Request:
   * Length: 4
   * Value:
     * u32: bits per pixel
 * Response:
   * Length: 4
   * Value:
     * u32: bits per pixel

The response may not be the same as the request so it must be checked. May be the previous depth or 0 for unsupported.

#### Get pixel order
 * Tag: 0x00040006
 * Request:
   * Length: 0
 * Response:
   * Length: 4
   * Value:
     * u32: state
 * State:
   * 0x0: BGR
   * 0x1: RGB

#### Test pixel order
 * Tag: 0x00044006
 * Request:
   * Length: 8
   * Value:
     * u32: state (as above)
 * Response:
   * Length: 8
   * Value:
     * u32: state (as above)

Response is the same as the request (or modified), to indicate if this configuration is supported (in combination with all the other settings). Does not modify the current hardware or frame buffer state.

#### Set pixel order
 * Tag: 0x00048006
 * Request:
   * Length: 4
   * Value:
     * u32: state (as above)
 * Response:
   * Length: 4
   * Value:
     * u32: state (as above)

The response may not be the same as the request so it must be checked. 

#### Get alpha mode
 * Tag: 0x00040007
 * Request:
   * Length: 0
 * Response:
   * Length: 4
   * Value:
     * u32: state
 * State:
       * 0x0: Alpha channel enabled (0 = fully opaque)
       * 0x1: Alpha channel reversed (0 = fully transparent)
       * 0x2: Alpha channel ignored

#### Test alpha mode
 * Tag: 0x00044007
 * Request:
   * Length: 4
   * Value:
     * u32: state (as above)
 * Response:
   * Length: 4
   * Value:
     * u32: state (as above)

Response is the same as the request (or modified), to indicate if this configuration is supported (in combination with all the other settings). Does not modify the current hardware or frame buffer state.

#### Set alpha mode
 * Tag: 0x00048007
 * Request:
   * Length: 4
   * Value:
     * u32: state (as above)
 * Response:
   * Length: 4
   * Value:
     * u32: state (as above)

The response may not be the same as the request so it must be checked.

#### Get pitch
 * Tag: 0x00040008
 * Request:
   * Length: 0
 * Response:
   * Length: 4
   * Value:
     * u32: bytes per line

#### Test pitch
 * Tag: 0x00044008
 * Request:
   * Length: 8
   * Value:
     * u32: bytes per line
 * Response:
   * Length: 8
   * Value:
     * u32: bytes per line

Response is the same as the request (or modified), to indicate if this configuration is supported (in combination with all the other settings). Does not modify the current hardware or frame buffer state.

#### Set pitch
 * Tag: 0x00048008
 * Request:
   * Length: 4
   * Value:
     * u32: bytes per line
 * Response:
   * Length: 4
   * Value:
     * u32: bytes per line

The response may not be the same as the request so it must be checked. May be the previous pitch or 0 for unsupported.

#### Get virtual offset
 * Tag: 0x00040009
 * Request:
   * Length: 0
 * Response:
   * Length: 8
   * Value:
     * u32: X in pixels
     * u32: Y in pixels

#### Test virtual offset
 * Tag: 0x00044009
 * Request:
   * Length: 8
   * Value:
     * u32: X in pixels
     * u32: Y in pixels
 * Response:
   * Length: 8
   * Value:
     * u32: X in pixels
     * u32: Y in pixels

Response is the same as the request (or modified), to indicate if this configuration is supported (in combination with all the other settings). Does not modify the current hardware or frame buffer state.

#### Set virtual offset
 * Tag: 0x00048009
 * Request:
   * Length: 8
   * Value:
     * u32: X in pixels
     * u32: Y in pixels
 * Response:
   * Length: 8
   * Value:
     * u32: X in pixels
     * u32: Y in pixels

The response may not be the same as the request so it must be checked. May be the previous offset or 0 for unsupported.