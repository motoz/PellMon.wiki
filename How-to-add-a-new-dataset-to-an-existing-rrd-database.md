,on raspbian.

Install librrd-simple-perl. It is not included in raspbian but it can be downloaded from debian testing. [http://packages.debian.org/sid/all/librrd-simple-perl/download](http://packages.debian.org/sid/all/librrd-simple-perl/download)

Install with dpkg -i librrd-simple-perl_1.44-1_all.deb

Save this as addsource.pl:

```perl
use strict; 
use RRD::Simple (); 
my $rrd = RRD::Simple->new();
my $rrdfile=$ARGV[0];
my $source=$ARGV[1];
my $type=$ARGV[2];
chomp($type);
$rrd->add_source($rrdfile, $source => $type);
```

run as eg: 
```
perl addsource.pl rrd.db newdataset GAUGE
```
or
```
perl addsource.pl rrd.db newdataset COUNTER
```
"newdataset" will be added as the last dataset in the RRD


