All the code on this page is one program, it is very extensively documented and should serve as a basic introduction to Go and the [unthermo](https://godoc.org/bitbucket.org/proteinspector/ms/unthermo) library.
For more information on the language, visit the [Go documentation](http://golang.org/doc/effective_go.html) pages.

The printspectrum tool prints out the spectrum (mz and intensity values) of a
Thermo RAW File.

Every line of the output is a peak registered by the mass spectrometer
characterized by an m/z value in Da and an intensity in the mass spectrometer's unit of abundance


	package main

	import (
		"bitbucket.org/proteinspector/ms"
		"bitbucket.org/proteinspector/ms/unthermo"
		"flag"
		"fmt"
		"log"
		
	)

Every Go program with a main function starts with _package main_.
The _ms_ and _unthermo_ library are imported to read a RAW file. _fmt_ and _log_ packages are for output to stdout and stderr. The _flag_ package is used to set a default RAW file on the playground, and give the user the chance to read out their own files with the -raw flag on command line.

	func main() {
		var scannumber int
		var filename string

		//Parse arguments
		flag.IntVar(&scannumber, "sn", 1, "the scan number")
		flag.StringVar(&filename, "raw", "small.RAW", "name of the RAW file")
		flag.Parse()

Scan number and filename are set by command line flags.

		file, err := unthermo.Open(filename)
		if err != nil {
			log.Fatal(err)
		}
		defer file.Close()

The RAW file is opened by the unthermo library, its handle is saved in variable file. If there is an error opening the file, the error is written to stderr. The defer statement defers closing the file to the end of the program.

		printspectrum(file.Scan(scannumber))
	} //end main


	func printspectrum(scan ms.Scan) {
		for _, peak := range scan.Spectrum() {
			fmt.Println(peak.Mz, peak.I)
		}
	}

An ms.Scan contains a spectrum, which is an array of peaks. For each peak, the m/z and intensity are printed, separated by space.