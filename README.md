# ssh

An SSH client for Foundation programs: commands, shells and connections to other places over one encrypted line.

- `Open` connects to the server that a `Config` describes, checks who it is, and logs in. `To` returns the usual settings.
- `Run` runs a `Command` until it ends and returns its output, what it said about errors, and how it ended.
- `Start` starts a program to speak with it while it runs: `Parts` gives what comes from it, and `Input` sends to it,
  tells it about a new size of its terminal, and sends signals.
- `Shell` starts a shell in a terminal, and `Subsystem` a service such as `sftp`.
- `Connect` reaches another place from the server on, as the option `-L` of ssh does.
- `Quoted` puts a word between quotes for the shell on the server. Use it for all that comes from somewhere else.

The ways to log in are a `Password`, a `Key`, or an `Agent` that keeps the keys. They are tried in order, and a server
may want more than one. Keys come from [sshkey](https://github.com/mirkobrombin/foundation-sshkey), and so does the list
of known servers. A server that is not in it ends in the error `Stranger`, before it hears of any password. Show its
fingerprint to somebody, add its key to `Hosts`, and try again. One with another key than before ends in `Changed`.

Any number of tasks can use clones of the `Handle` at the same time. OpenSSH allows ten programs at once on a connection
unless `MaxSessions` says otherwise. When the connection is lost, all of them hear of it, and `Open` makes a new one.

A program goes on when nobody sends to it any more, but it hears that there is no more input. When `Life` is dropped, its
session ends, and it finds that nobody reads what it writes. Without a terminal it is not killed.

## Methods

- Keys are agreed on with Curve25519 or ECDH on the curves of NIST, and changed after a GiB or when the server wants it.
- Servers show a key of Ed25519, ECDSA or RSA, the last one with SHA-2 only.
- Packets are protected with AES in Galois mode, or in counter mode with HMAC and SHA-2.
- The countermeasure against the Terrapin attack is on when the server knows it.

There is no compression, no exchange that withstands quantum computers, no ChaCha20, no certificates, and nothing that is
known to be weak. The client takes no connections from the server on, as the options `-R` and `-A` of ssh do, and it does
not read `~/.ssh/config`.

## Use

```
dependency ssh ^0.1.0 registry foundation
dependency sshkey ^0.1.0 registry foundation
```

```foundation
import ssh
import sshkey

// Tells how much room is left for a folder of a server.
task room(
    $key String,
    $known String,
    $folder String
) Result<String, ssh.Error> {
    const private = sshkey.ParsePrivate(key, "") else reason {
        return .Err(.Refused(reason = sshkey.Reason(reason)))
    }
    var config = ssh.To("files.example", "ada")
    config.Ways.Push(.Key(key = private.Key.Copy()))
    config.Hosts = sshkey.ParseHosts(known)
    const opening = ssh.Open($config)
    const opened = $opening.wait()
    const client = opened else reason {
        return .Err(reason)
    }
    const line = "df -h " + ssh.Quoted(folder)
    const running = client.Handle.Run(ssh.Command(line))
    const ran = $running.wait()
    const closing = $client.Close()
    $closing.wait()
    const output = ran else reason {
        return .Err(reason)
    }
    const words = output.Text() else {
        return .Ok("")
    }
    .Ok(words)
}
```

The tests speak with a small server of their own. The client was also tried with OpenSSH 9.6 and Dropbear 2022.83, with
each of its methods, and with keys that change every MiB.

## License

MIT OR Apache-2.0.
