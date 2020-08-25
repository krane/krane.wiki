### Mac
```sh
curl -L https://github.com/biensupernice/krane/releases/download/{version}/krane_{version}_darwin_amd64.tar.gz | tar xz && chmod +x krane
```

### Linux
```sh
curl -L https://github.com/biensupernice/krane/releases/download/{version}/krane_{version}_linux_386.tar.gz| tar xz && chmod +x krane
```

### Docker
```sh
docker run -d --name=krane \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v ~/.ssh/authorized_keys:/root/.ssh/authorized_keys  \
    -p 8500:8500 biensupernice/krane
```

Once you have installed Krane using one of the above methods, you'll need to create a pair of keys that are used for authenticating the users that will be interacting with Krane.

## Creating authentication keys

```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com" -m 'PEM'

-t type
-b bytes
-C comments
-m key format
```

This will generate 2 different keys, a `private` & `public (.pub)` key. The `private key` is kept on the user's machine, the `public key` is stored where Krane is running and appended to the file `authorized_keys`