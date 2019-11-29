**Addressing**

Please see this list for L2 and L3 addressing for the AutoGOLE environment.

Layer 2: VLANs 1779-1799 will be used for the Automated GOLE on all interconnecting links.

Layer 3: The AutoGOLE uses prefix 10.250.xx.yy/24 where xx are the AutoGOLE VLAN
numbers 79-97 (abbreviation of full AutoGOLE VLAN range: 1779-1799) and
yy is the GOLE/Network Identifier, this is assigned as below:

	10.250.xx.1 	NetherLight 	urn:ogf:network:openflow.netherlight.net:2016:topology:ps1?vlan=1779-1799
	10.250.xx.2 	StarLight
	10.250.xx.3 	MAN LAN
	10.250.xx.4 	CzechLight
	10.250.xx.5 	NORDUnet
	10.250.xx.6 	CERN
	10.250.xx.7 	UvA
	10.250.xx.8 	PSNC
	10.250.xx.9 	JGN2
	10.250.xx.10 	AIST
	10.250.xx.11	KDDI-Labs
	10.250.xx.12	Caltech
	10.250.xx.13	Univ of Essex
	10.250.xx.14	i2CAT
	10.250.xx.15	CESNET
	10.250.xx.16	GÉANT
	10.250.xx.17	KrLight/KISTI
	10.250.xx.18	GLORIAD (Chicago)
	10.250.xx.19	GLORIAD (Seattle)
	10.250.xx.20	SingAREN (GLIF 2013)
	10.250.xx.21	AMPATH
	10.250.xx.22	SouthernLight
	10.250.xx.23	ESnet
	10.250.xx.24	SURFnet / SURFnet at CERN
	10.250.xx.25	SINET
	10.250.xx.26	Canarie/MOXY

	10.250.xx.27	TWAREN
	10.250.xx.28	TWAREN

	10.250.xx.32	PS, 10g 	urn:ogf:network:lsanca.pacificwave.net:2016:topology:irnc-10g02.lsanca
	10.250.xx.33 	PS, 10g 	urn:ogf:network:snvaca.pacificwave.net:2016:topology:irnc-10g01.snvaca
 	10.250.xx.34  	PS, 10g  	urn:ogf:network:sttlwa.pacificwave.net:2016:topology:irnc-10g02.sttlwa
  	10.250.xx.35   	DTN, 100g   	urn:ogf:network:lsanca.pacificwave.net:2016:topology:dtn0.lsanca
  	10.250.xx.36    Seattle  	urn:ogf:network:sttlwa.pacificwave.net:2016:topology:irnc-100g01.sttlwa
  	10.250.xx.37   	Los Angeles   	urn:ogf:network:lsanca.pacificwave.net:2016:topology:irnc-100g01.lsanca

  	10.250.xx.38   	PacWave IRNC DTN Seattle   	urn:ogf:network:sttlwa.pacificwave.net:2016:topology:irnc-dtn01.sttlwa
  	10.250.xx.39    PacWave IRNC DTN II  	urn:
  	10.250.xx.41   	PacWave IRNC DTN III  	urn:
  	10.250.xx.42   	PacWave Tokyo  I 	urn:
  	10.250.xx.43   	PacWave Tokyo  II 	urn:
  	10.250.xx.44   	PacWave Tokyo  III 	urn:

	10.250.xx.50	iCAIR 1 (Chicago)
	10.250.xx.51	iCAIR 2 (Chicago)
	10.250.84.40	RNP (vlan 1804 @ rjo-1 endpoint)

	DTN VLAN 2038 specific:
	10.250.38.60 SURFsara DTN I
	10.250.38.61 SURFsara DTN II
	10.250.38.62 SURFsara DTN III
	10.250.38.63 SURFsara DTN IV
	10.250.38.64 SURFnet DTN AMS
	10.250.38.65 SC'18-Dallas DTN 
	10.250.38.66 NIKHEF DTN

	VLAN 1057 and VLAN 1058 specific:
	10.250.57.xx	MANLAN
	10.250.58.xx	WIX

	VLAN range 3985-3989 (Persistent Multiresource Infrastructure) specific:
	(10.250.85.xx as base example below)
	10.250.85.1 	NetherLight
	10.250.85.2 	StarLight
	10.250.85.6 	CERN DTN by SURF
	10.250.85.7 	UvA DTN
	10.250.85.22	SouthernLight/RNP DTN
	10.250.85.23	ESnet DTN
	10.250.85.24	SURFnet DTN AMS
  	10.250.85.35   	PacWave DTN, 100g   	urn:ogf:network:lsanca.pacificwave.net:2016:topology:dtn0.lsanca
  	10.250.85.36    PacWave Seattle  	urn:ogf:network:sttlwa.pacificwave.net:2016:topology:irnc-100g01.sttlwa
  	10.250.85.37   	PacWave Los Angeles   	urn:ogf:network:lsanca.pacificwave.net:2016:topology:irnc-100g01.lsanca
  	10.250.85.38   	PacWave IRNC DTN Seattle   	urn:ogf:network:sttlwa.pacificwave.net:2016:topology:irnc-dtn01.sttlwa
	10.250.85.50	iCAIR DTN1 (Chicago)
	10.250.85.51	iCAIR DTN2 (Chicago)
	10.250.85.67 	CERN DTN by Caltech
	10.250.85.68 	TIFR DTN
	10.250.85.70 	SC'19 Showfloor DTN1
	10.250.85.71 	SC'19 Showfloor DTN2
	10.250.85.72 	SC'19 Showfloor DTN3
