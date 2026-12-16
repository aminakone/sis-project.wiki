# Problems and lessons

1. **VM clock behind.** `apt` rejected the package lists as "not valid yet" and the Docker build failed. Fixed by setting the clock. Lesson: check `date` before building.
2. **shellcheck SC2148.** The empty `push.sh` placeholder had no shebang. Fixed by writing the real script.
3. **Divergent branches.** After a pull request merged, local `develop` held a duplicate commit. Fixed with `git reset --hard origin/develop` after confirming the diff was empty.
4. **Database readiness.** A check without `-h` can pass during initialisation. Using the TCP address waits for the final server.
