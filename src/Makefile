NATIVE_TARGETS := darwin_arm64 linux_amd64 linux_arm64

fatpack:
	rm -rf local
	cpm install --target-perl 5.24
	set -e; cd local/lib/perl5/Perl/Standalone; \
	for dir in Native/Bridge TLS/Native/Images; do \
		for target in $(NATIVE_TARGETS); do \
			test -s "$$dir/$$target.pm" || { echo "Missing $$dir/$$target.pm" >&2; exit 1; }; \
		done; \
		find "$$dir" -name '*.pm' $(foreach target,$(NATIVE_TARGETS),! -name '$(target).pm') -delete; \
	done; \
	rm -f Native/CLI.pm Native/Image.pm Native/Windows.pm
	# Keep the BearSSL and sse2neon license notices in the TLS images.
	fatpack-simple --cache ~/.perl-cpm/.fatpack-cache --exclude-strip 'Perl/Standalone/TLS/Native/Images/' binary-install -o ../binary-install
	perl-gzip-script -i ../binary-install
	chmod +x ../binary-install
	perl-cpan-index-generate local > index.txt
