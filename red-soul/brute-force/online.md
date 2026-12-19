<div>
    <h1>Online Brute Force</h1>
</div>

---

For online brute force, we are using **Hydra**. Hydra is a powerful network brute force tool that supports numerous protocols, including HTTP, FTP, SSH, Telnet, and more. It is designed to perform brute-force attacks against various network services and gain unauthorized access to protected resources. It's a command-line tool that is available on most operating systems, including Windows, Linux, and macOS.

Github: [vanhauser-thc/thc-hydra](https://github.com/vanhauser-thc/thc-hydra/)

---

### Usage

To use Hydra, you need to provide the necessary authentication parameters for the target service or protocol.

```
hydra [options] <target> <service> [params]
```

#### FTP

```sh
hydra -l username -P /path/to/passwords.txt ftp://<target>
```

This command tries to brute-force the FTP server at `<target>` with the usernames and passwords specified in the file `/path/to/passwords.txt`.

#### SSh

```sh
hydra -l username -P /path/to/passwords.txt ssh://<target>
```

This command tries to brute-force the SSH server at `<target>` with the usernames and passwords specified in the file `/path/to/passwords.txt`.

#### HTTP

```sh
hydra -l admin -P /path/to/passwords.txt <target> http-post-form "/login.php:username=admin&password=^PASS^:Invalid Password!"
```

This command tries to brute-force an HTTP login form at `<target>` (target must be an IP address).
