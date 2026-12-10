# System Architecture and Implementation Notes

## 1. Node arrangement

The project uses a three-node Raspberry Pi-based LoRa arrangement for telemetry transmission, reception, and coordination using SX126X radio modules. Confirm the exact role and board assignment of each node from the final implementation before publishing.

## 2. Telemetry path

1. Obtain telemetry from the connected-vehicle dataset or the configured sensor/data source.
2. Form a structured telemetry message.
3. Apply the selected security mode:
   - Baseline: no application-layer encryption
   - AES-128-CBC with HMAC-SHA256: confidentiality plus message authentication
   - AES-128-GCM: authenticated encryption
4. Transmit through the LoRa link.
5. At the receiver, validate/authenticate and process the packet.
6. Use acknowledgement and timeout-based retransmission where enabled.
7. Record delivery and timing metrics.

## 3. Replay and duplicate handling

The documented design uses sequence-number-based duplicate and replay packet rejection. The receiver should maintain the relevant per-sender sequence state and reject stale or already-processed packets according to the actual implementation.

Do not describe this as complete replay protection without confirming how sequence state is initialized, persisted, and protected across restarts.

## 4. Priority scheduling

The RSSI-aware scheduling mechanism allocates transmission grants based on received signal strength and uses bounded consecutive grants. Its behaviour is compared with conventional FIFO coordination.

The exact RSSI thresholds, grant policy, fairness rule, and bound must be documented from the actual source code/configuration rather than guessed.

## 5. Reliability

ACK-based recovery uses acknowledgements and timeout-based retransmission. Document the actual timeout, retry limit, ACK format, and duplicate handling from the source code.

## 6. Security notes

- Never commit AES keys, HMAC secrets, USB key contents, tokens, or passwords.
- Use a configuration example containing placeholders only.
- Keep cryptographic mode and authentication behaviour explicit.
- For CBC, ensure integrity authentication is checked before accepting decrypted payloads; document the implemented order.
- For GCM, document nonce/IV handling and uniqueness requirements based on the actual implementation.

## 7. Measurement separation

Classify every reported result as one of:
- Hardware measured
- Software-generated / emulated
- MATLAB simulated

Do not combine these categories in a single chart without clearly identifying them.
