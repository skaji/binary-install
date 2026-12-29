fatpack:
	rm -rf local
	cpm install --target-perl 5.24
	fatpack-simple --cache ~/.perl-cpm/.fatpack-cache --exclude-strip 'Perl/Pure/TLS/AESGCM.*' binary-install -o ../binary-install
	perl-gzip-script -i ../binary-install
	chmod +x ../binary-install
	perl-cpan-index-generate local > index.txt
