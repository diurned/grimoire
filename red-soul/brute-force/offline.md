<div>
    <h1>Offline Brute Force</h1>
</div>

---

For offline brute force, we are using **Hashcat**. Hashcat is a powerful password cracking tool that supports a range of hash algorithms. To use hashcat, you will need a list of hashes to crack and a list of possible passwords to try. You can then use hashcat to try each password in turn and see if it matches any of the hashes.

Website: [hashcat.net](https://hashcat.net/hashcat/)
Github: [hashcat/hashcat](https://github.com/hashcat/hashcat/)

---

## Usage

To use Hashcat, you need to provide the necessary parameters for the hash.

```
hashcat [options]... hash|hashfile|hccapxfile [dictionary|mask|directory]...
```

### MD2

```sh
hashcat -a 0 -m 900 hashes.txt wordlist.txt
```

This command tries to brute-force the FTP server at `<target>` with the usernames and passwords specified in the file `/path/to/passwords.txt`.

### MD4

```sh
hashcat -a 0 -m 0 hashes.txt wordlist.txt
```

### MD5

```sh
hashcat -a 0 -m 0 hashes.txt wordlist.txt
```

### SHA1

```sh
hashcat -a 0 -m 100 hashes.txt wordlist.txt
```

### SHA256

```sh
hashcat -a 0 -m 1400 hashes.txt wordlist.txt
```

### SHA512

```sh
hashcat -a 0 -m 1700 hashes.txt wordlist.txt
```
