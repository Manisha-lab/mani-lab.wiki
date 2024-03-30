# Definition:
Script Actions are event handlers; server-side script logic that executes in response to events

## Example:
I have a scoped application OnDemand syauto_script creating a custom event. This scheduled event (gs.eventScheduled : code below) is basically creating a script which kicks a script action

gs.eventQueueScheduled('x_abc_scope.trigger_next_sch', scheduleGr, "trigger_next_job", scheduleGr.getUniqueValue(), gdt);
The script action contains a script which needs to trigger a schedule script execution (sysauto_Script).

When the scheduled event runs, I am not able to see the script action 'script' not getting executed. Below is the script within the script action. The script action is created on the scoped app.

// here parm2 is coming from the event
`try {`
    `gs.info('Trigger next schedule job starting <--');`
    `var schedGr = new GlideRecord("sysauto_script");`
    `if (schedGr.get(event.parm2)) {`
        `gs.executeNow(schedGr);`
        `gs.info("Triggered for sysauto_script");`
    `}`
`} `
`catch (ex) {`

  `throw new Error('Unable to find sysauto_script with sys_id  passed from event '+ex.message);`

`}`
