# Debugging sandboxed Legato apps using strace

Debugging sandboxed Legato apps with `strace` is a bit more complicated than debugging unsandboxed apps because `strace` has to execute within the sandbox.


## Make strace available inside the sandbox

There are two ways to make `strace` available within the sandbox.  One way involves changing the `.adef` and reinstalling the app.  The other way involves dynamically manipulating the sandbox.


### Dynamically manipulate the sandbox

This method is quicker, but doesn't persist through reboots so there is a bit of setup effort every reboot.  There is a tool on the target called `debugCfg` which can be used to put executables into sandboxes.  There are two convenience wrappers for this program named `straceCfg` and `gdbCfg` (not described on this page).  In order to make `strace` available in the sandbox, run `straceCfg yourAppName` or `debugCfg yourAppName /usr/bin/strace`.  To remove `strace` from the sandbox, add a `--reset` as the last parameter to either of the previous commands.


### Modify the app to include strace

Add a requires/file section to the `.adef` file to put `strace` into the sandbox.

    requires:
    {
        file:
        {
            /usr/bin/strace /bin/
        }
    }

Now build and install the app.


## Running strace

There are two main ways to run `strace`.  One is to have strace spawn a process and monitor it and the other is to attach `strace` to an existing process.

### Spawn a process with strace

`app runProc yourApp --exe=strace -- newProcessExecutable`


### Attach strace to an existing process

``app runProc yourApp --exe=strace -- -p `pidof processNameToAttachTo` ``


## Prevent the relevant process from starting

If the event you are trying to capture happens quickly after the process starts, then it will be difficult to attach to the process in time. If the `faultAction` in the `.adef` is `ignore`, then this is not a problem because the process can just be spawned again manually.  Other `faultAction` values are likely to cause issues so in this case the `faultAction` should be changed to `ignore` or the process should not be started when the app starts.  To prevent the process from starting when the app starts, find the section in the `.adef` like this and comment out the relevant process line.  Then build and install the app again.

    processes:
    {
        run:
        {
            // (processWithBug)
            (anotherProcess)
        }
    }