# Suspend / resume — QMI/QRTR re-announce bug

The top open kernel bug on this machine.

## Symptom

After **s2idle** suspend/resume, PipeWire loses audio + camera (falls back to
"Dummy Output"), even though the hardware is still alive:

- `remoteproc` still reports `running`
- `aplay -l` and `v4l2-ctl` still list the devices

The kernel log shows QRTR/QMI failing to re-announce services on resume:

```
failed to announce new service
failed while handling packet from 7:-2
qcom-pcie Timeout waiting for L2 entry
```

## Diagnosis

The QMI/QRTR service announcement does not survive resume. Hardware stays up,
but the userspace services (PipeWire, WirePlumber) lose their QMI handles and
don't get re-registered.

## Workaround

Restart WirePlumber / PipeWire to re-discover the devices (not a real fix —
loses state).

## Proper fix (open)

Make suspend/resume restore QMI/QRTR cleanly — re-announce services on resume,
and fix the `qcom-pcie` L2-entry timeout. This is the #1 kernel work item after
the NPU.

## Related: EC fan on resume

The EC driver's resume hook logs `fan_set_suspend(0) failed: -6` on some resumes
— the EC isn't responding to the fan command during early resume. Cosmetic
(thermal governor re-asserts), but worth folding into the suspend/resume fix.
