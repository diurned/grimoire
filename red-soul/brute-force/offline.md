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

To see hash and attack modes, you can use the `-hh` flag.

```sh
hashcat -hh
```

| mode | flag |
|---|---|
| Wordlist | `0` |
| Combination | `1` |
| Brute-force | `3` |
| Hybrid | `6/7` |

| hash | flag |
|---|---|
| MD2 | `40084` |
| MD4 | `900` |
| MD5 | `0` |
| SHA1 | `100` |
| SHA256 | `1400` |
| SHA512 | `1700` |

### Wordlist

The wordlist attack (`-a 0`), reads a text file line by line and tries each line as a password.

```sh
hashcat -a 0 -m 0 hashes.txt wordlist.txt
```

### Brute-force (mask)

The mask attack (`-a 3`) generates candidates from a mask. One placeholder per character of the password. It is a brute-force attack whose keyspace you control, which makes it far cheaper than trying every possible combination.

```
- [ Built-in Charsets ] -

  ? | Charset
 ===+====================================
  l | abcdefghijklmnopqrstuvwxyz [a-z]
  u | ABCDEFGHIJKLMNOPQRSTUVWXYZ [A-Z]
  d | 0123456789                 [0-9]
  h | 0123456789abcdef           [0-9a-f]
  H | 0123456789ABCDEF           [0-9A-F]
  s |  !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~
  a | ?l?u?d?s
  b | 0x00 - 0xff
```

```sh
hashcat -a 3 -m 0 hashes.txt ?a?a?a?a?a?a

# 8 lowercase letters: aaaaaaaa - zzzzzzzz
hashcat -a 3 -m 0 hashes.txt ?l?l?l?l?l?l?l?l

# "password" followed by 1 digit: password0 - password9
hashcat -a 3 -m 0 hashes.txt password?d
```

A mask has a fixed length, so it only finds passwords of that exact length. Use `--increment` to try several lengths in one run.

```sh
hashcat -a 3 -m 0 hashes.txt ?l?l?l?l?l?l --increment --increment-min 4 --increment-max 8
```

### Rules

<div align="center"><p><code>TODO</code></p></div>
