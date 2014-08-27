The following function opens a file and stops the program if something goes wrong. If nothing goes wrong, the file is closed at the end of the function.

	file, err := unthermo.Open("/path/to/file.RAW")
		if err != nil {
			log.Fatal(err)
		}
	defer file.Close()


This code loops over all scans in file, selects the MS1 scans, extracts the spectra, then wastes them.

	for i := 1; i <= file.NScans(); i++ {
		scan := file.Scan(i)
		if scan.MSLevel == 1 {
			spectrum := scan.Spectrum()
			//insert useful code using spectrum
			spectrum = nil
			}
		}
	}
