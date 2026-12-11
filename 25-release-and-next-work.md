# CityCalls release and next work

## P0. Verify on staging before rollout

- [ ] Deploy the backend to staging. Confirm MongoDB uses a replica set and the unique booking-attempt index has been created. Install admin, customer and vendor builds against the same environment.
- [ ] Run a fixed-price booking from the customer app through admin dispatch, vendor accept and arrival, work, completion proof, customer confirmation and collection. Check the invoice and receipt totals in admin and both apps.
- [ ] Run an appliance repair booking. Share an estimate, verify that work is blocked while approval is pending, approve it from the customer app and finish the job. Run a rejection case and verify that it returns to the intended follow-up path.
- [ ] Exercise weak-network cases on a physical Android device. Retry a booking after its response is lost, take the final available slot from two sessions and reconnect a vendor device with a large queue. Confirm there is one booking per attempt and field updates sync in order.
- [ ] Verify WhatsApp completion OTP, push delivery and gateway payments with staging provider credentials. Check rejected, delayed and duplicate payment callbacks using the provider's sandbox.
- [ ] Review vendor screens on narrow and large devices, with increased text size and in bright daylight. Include technician and owner roles, empty/loading/error states, and the Android back and refresh behavior. Run Flutter widget suites in CI or on a host where the test runner is allowed.

## P1. Pilot resident-shared Mygate invites

- [ ] Choose one Mygate society. Confirm the resident's visiting-help invite process, code lifetime and guard procedure with the facility team.
- [ ] Run the full visit with a resident, technician and guard. Verify invite sharing, arrival, blocked entry, removal, a changed visit time and technician substitution. When an appointment changes, confirm that the resident revokes or replaces the original invite in Mygate.
- [ ] Have dispatch track gate wait time, blocked visits, stale invites and manual approvals during the pilot. Review the findings before enabling the flow more widely.
- [ ] Add durable retries and delivery tracking for booking and gate notifications. Keep invite codes out of notification payloads and activity logs.

## P2. Expand gate coverage

- [ ] For societies that want a CityCalls-managed gate, scope guard accounts to a society and build pass verification, single-use redemption and check-in/check-out audit. Pilot with one gate before rollout.
- [ ] For Mygate automation, confirm CityCalls partner access, supported technician categories, society enrolment, invite creation and revocation, and verified check-in events. Implement and test the partner connection once the necessary access is available.
