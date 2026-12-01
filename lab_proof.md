### Lab proof
Screnshot 1: is proof I didn't understand a thing... so I copied the code provided at the checkpoint.
Screenshot 2: once I run the copied code, it gave me this message. Which means that the error happened because my print code at the bottom uses the keys 'id' and 'type'. I previously named those keys "sensor_id" and "sensor_type", so Python can't find 'id'. So i will change the keys.
Screenshot 3: returned an small indentation error, I corrected it.
Screenshot 4: checkpoint for step 3, had an error: "Motion in AWAY mode triggers alert: False' , when it should be TRUE. Why: return makes Python stop the function. The old else: return False answered "no alert" for every sensor that wasn't smoke or temperature, so Python never got to the motion and door checks. Deleting it lets those sensors reach their own checks.
Screenshot 5: checkpoint for step 5 failed. It had 2 errors to fix: The alerts are text, but trigger_alert expects dictionaries, and the security check ignores the reading (raises an alert whenever the system is AWAY, even if there's no motion (False) or the door is "CLOSED". It also skips the rule that an open door during SLEEP is an alert. The should_trigger_security_alert already handles all of this, so call it instead.)
Screenshot 6: The error means process_reading gave back nothing (None) instead of a list of alerts. So somewhere, process_reading isn't reaching return alerts. The return alerts line was missing at the end of process_reading.
Screenshot 7: example of the final output.
