Here you can find functions that work on a spectrum.

An ms.Spectrum is nothing but a slice of ms.Peaks. ms.Peaks are in turn structs of two floats called Mz and I, m/z and intensity. The following code extracts the first peak and prints it along with its field names:

	var peak ms.Peak
	peak = spectrum[0]
	fmt.Printf("%+v\n", peak)
outputs: 

	{Mz:202.60682348271376 I:1938.1174}

**maxPeak** returns the maximally intense peak within the supplied spectrum

	func maxPeak(spectrum ms.Spectrum) (maxIn ms.Peak) {
		for _, peak := range spectrum {
			if peak.I >= maxIn.I {
				maxIn = peak
			}
		}
		return
	}


**mzFilter** outputs the peaks around the supplied mz, with a tolerance in parts per million

	func mzFilter(spectrum ms.Spectrum, mz float64, tol float64) ms.Spectrum {
		return mzIntervalFilter(spectrum, mz-10e-6*tol*mz, mz+10e-6*tol*mz)
	}

**mzIntervalFilter** filters the spectrum for mz's within the interval [min,max), including minMz and excluding maxMZ. A spectrum is sorted by m/z so we can do binary search for two endpoint peaks and get the peaks between them. This gets us O(lg(N)) performance, instead of going over every peak in the spectrum which is O(N).

	func mzIntervalFilter(spectrum ms.Spectrum, minMz float64, maxMz float64) ms.Spectrum {
		lowi := sort.Search(len(spectrum), func(i int) bool { return spectrum[i].Mz >= minMz })
		highi := sort.Search(len(spectrum)-lowi, func(i int) bool { return spectrum[i+lowi].Mz >= maxMz })

		return spectrum[lowi : highi+lowi]
	}
