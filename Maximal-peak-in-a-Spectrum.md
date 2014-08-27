	//maxPeak returns the maximally intense peak within the supplied spectrum
	func maxPeak(spectrum ms.Spectrum) (maxIn ms.Peak) {
		for _, peak := range spectrum {
			if peak.I >= maxIn.I {
				maxIn = peak
			}
		}
		return
	}
