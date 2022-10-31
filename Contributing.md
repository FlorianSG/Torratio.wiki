# Contributing

Feel free to improve this software!

## Houston, we found a Bug!

If you have encountered a problem while using **Torratio**, first [open an issue tagged as "bug"][1].
Give as much details as possible about your environment (operating system, python version, command line options...).
Try reproducing the bug with `--log-level DEBUG` in daemon mode or `log_level=logging.DEBUG` with the API.

If you identified the origin of the bug in the code, specify it (file, line).
Even better, if you have a fix, don't hesitate to add it!

<!-- TO-DO: add bug-fix proposal via pull-request -->

## Adding a new Feature

### Feature proposal

The best option is yet to do it yourself.
Nothing more simple!

First, [fork **Torratio**][3].
Then, clone locally and create a new branch:

```sh
git clone https://github.com/<your_username>/Torratio
git checkout -b feature/{my_feature_name}
```

Implement your feature, commit and push:

```sh
git commit -m "Adding a new feature to Torratio"
git checkout push origin feature/{my_feature_name}
```

Finally, [open a pull request][4].


### Feature request

If you want a new feature and you don't know how to do it yourself, you can [open an issue tagged as "enhancement"][2].

[1]: https://github.com/FlorianSG/Torratio/issues/new?labels=bug
[2]: https://github.com/FlorianSG/Torratio/issues/new?labels=enhancement
[3]: https://github.com/FlorianSG/Torratio/fork
[4]: https://github.com/FlorianSG/Torratio/compare