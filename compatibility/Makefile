.PHONY: ls install test report clean add

# Maven runs in the same pinned image as the parent SDK Makefile so no host JDK is required.
DOCKER_IMAGE := maven:3.9-eclipse-temurin-25

# The shared webhooks lives at packages/sdk/compatibility/webhooks -- one level above java/ -- so
# mount packages/sdk (this dir's great-grandparent) at /app and work under java/compatibility. That
# keeps ../../../compatibility/webhooks reachable from every version dir, on host and in CI alike.
SDK_ROOT := $(shell cd ../.. && pwd)
WORKDIR  := /app/java/compatibility

# Pinned version directories -- everything except shared/ and templates/.
# Version-ordered (0.1.0 0.9.0 0.10.0), not the glob's string order (0.1.0 0.10.0
# 0.9.0), so reports read oldest to newest. POSIX sort flags only: `sort -V` is a GNU
# extension that busybox lacks. The trailing slash is kept; -n reads the number before it.
VERSIONS := $(shell printf '%s\n' $(filter-out shared/ templates/,$(wildcard */)) | sort -t. -k1,1n -k2,2n -k3,3n)

# Belt and braces for the sort: an empty list would make the loops below a no-op
# that still exits 0, i.e. a green run that tested nothing. Scoped to the goals that
# need a version, so `make add` still works in a harness that has none yet.
ifneq ($(filter install test report,$(MAKECMDGOALS)),)
ifeq ($(strip $(VERSIONS)),)
$(error no version directories found in $(CURDIR))
endif
endif

# Run Maven in Docker, mounting the SDK tree and the ~/.m2 cache (faster repeat runs). Credentials
# and ENV are forwarded so the live healthcheck can run when supplied; without them it is skipped.
DOCKER_RUN := docker run --rm \
	-v "$(SDK_ROOT)":/app \
	-v "$(HOME)/.m2":/root/.m2 \
	-w $(WORKDIR) \
	-e MERCHANT_CLIENT_ID=$(MERCHANT_CLIENT_ID) \
	-e MERCHANT_CLIENT_SECRET=$(MERCHANT_CLIENT_SECRET) \
	-e ENV=$(ENV) \
	$(DOCKER_IMAGE)

# List the version directories under test.
ls:
	@echo "Compat versions:" $(VERSIONS:/=)

# Resolve dependencies for each pinned version into the shared ~/.m2 cache.
install:
	@$(DOCKER_RUN) bash -c 'set -e; for d in $(VERSIONS); do \
		echo "== install $$d =="; \
		( cd $$d && mvn -q -B dependency:resolve ); \
	done'

# Run the shared suite against every pinned version. Runs all versions even if one fails, then
# exits non-zero if any did -- so a single broken version is visible without masking the rest.
test:
	@$(DOCKER_RUN) bash -c 'rc=0; for d in $(VERSIONS); do \
		echo "== test $$d =="; \
		( cd $$d && mvn -q -B test ) || rc=1; \
	done; exit $$rc'

# CI variant of `test`: runs every version, writes per-version status to compat-report.tsv
# ("<version>\t<PASS|FAIL|ERROR (build)>"), and always exits 0. The workflow turns the file into a
# PR comment, so the merge is not blocked when an older published version is out of sync with the
# current API.
#
# A drifted surface reads as ERROR (build), not FAIL -- see README.md. One `mvn test` covers both,
# because it runs test-compile itself, so the status comes out of that one log rather than a second
# JVM start per version. The marker is surefire reporting, not javac complaining: an unresolvable
# dependency never reaches the compiler either, and a registry 429 is not a compatibility break.
report:
	@$(DOCKER_RUN) bash -c 'rm -f compat-report.tsv compat-reasons.tsv; for d in $(VERSIONS); do \
		v=$${d%/}; \
		echo "== test $$v =="; \
		if ( cd $$d && mvn -q -B test ) > $$v.log 2>&1; then \
			status=PASS; \
		elif ! grep -qE "Tests run:|maven-surefire-plugin:[^ ]*:test" $$v.log; then \
			status="ERROR (build)"; \
			mv $$v.log $$v.build.log; \
			echo "-- build output --"; tail -40 $$v.build.log; \
			printf "%s\t%s\n" "$$v" "$$(../../compatibility/reason.sh $$v.build.log)" >> compat-reasons.tsv; \
		else \
			status=FAIL; \
			cat $$v.log; \
			printf "%s\t%s\n" "$$v" "$$(../../compatibility/reason.sh $$v.log)" >> compat-reasons.tsv; \
		fi; \
		printf "%s\t%s\n" "$$v" "$$status" >> compat-report.tsv; \
	done; echo "== summary =="; cat compat-report.tsv'

# Remove per-version Maven build output.
clean:
	@for d in $(VERSIONS); do rm -rf $$d/target; done
	@rm -f compat-report.tsv compat-reasons.tsv *.log *.build.log

# Scaffold a new version directory from the template: make add VER=1.6.0
add:
	@test -n "$(VER)" || { echo "usage: make add VER=x.y.z"; exit 1; }
	@mkdir -p "$(VER)"
	@sed 's/__VERSION__/$(VER)/g' templates/pom.xml.tmpl > "$(VER)/pom.xml"
	@echo "Created $(VER)/ -- run 'make install' then 'make test'."
