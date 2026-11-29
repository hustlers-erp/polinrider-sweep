# polinrider-sweep

Protects every repository of **hustlers-erp** against the PolinRider malware with [PolinRider Bot Guard](https://github.com/divin-d1/polinrider-bot-guard).

Every 10 minutes the `sweep` workflow checks every branch of every repository in the organisation:

- a branch that was clean and gets infected is moved back to its last clean commit;
- a branch that was already infected gets a pull request that removes the malware;
- reports go to the private repository `hustlers-erp/polinrider-guard-state`.

The workflow uses the secret `GUARD_TOKEN`: a fine-grained token for hustlers-erp, all repositories, with Contents, Workflows, Issues and Pull requests read/write. Logs show counts only, so this repository can stay public.

To run it now: Actions → sweep → Run workflow.
