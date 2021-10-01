To translate you first have to create source files for translations, called ".ts" files. To do that run `make admc_ts` and `make adldap_ts`.

Then run Qt Linguist and open admc_ru/en.ts and adldap_ru/en.ts.

Edit translations and save.

Try to avoid polluting commit history with translation commits. Separate translation commits from normal source change commits and group translation commits together into few big commits.