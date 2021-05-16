An existing Angel project can be upgraded to Angel3 as follows
1. WARNING. Backup your existing code first as the following migration process cannot be reversed.
2. Run `dart pub outdated --mode=null-safety`. Make sure all the packages besides "angel_*" are upgradable.
3. Make sure all the Angel packages are upgradable by checking [Migrated Angel3 Packages](https://github.com/dukefirehawk/angel/wiki/Migrated-Angel3-Packages).
4. Update all `angel_*` packages in `pubspec.yml` by referring to the dependencies in [Angel Basic NNDB Starter Template](https://github.com/dukefirehawk/boilerplates/blob/master/pubspec.yaml).
5. Run `dart pub upgrade --null-safety`.
6. Run `dart migrate` to perform the migration.
7. Fix and resolve NNDB related warnings and errors.
8. Replace all `Angel` libraries in `pubspec.yml` with `Angel3` equivalent by referring to [Migrated Angel3 Packages](https://github.com/dukefirehawk/angel/wiki/Migrated-Angel3-Packages).
9. Update import in your project to use 'Angel3' packages.





