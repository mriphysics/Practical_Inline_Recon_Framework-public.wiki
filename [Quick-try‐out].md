## ✅ [Quick try-out]

We provide several ready-to-use demos in this repository — follow the steps below to quickly test them!

> 💽 Find the demo data in our Zenodo repository:
> 

### SENSE reconstruction

<aside>
💽

Data: RAW_SWI_forSENSE_integratedACS.dat

Code: `/SENSE_Recon_Demo`

</aside>

<img width="647" height="651" alt="image" src="https://github.com/user-attachments/assets/403e04e1-bad9-40ba-9b9e-1b44ab4d30fb" />

Magnitude (A, C) and phase images (B, D) for two echoes (A, B for the first echo, and C, D for the second echo) within a SWI sequence - reconstructed by the provided demo code. 

- ▶ Offline reconstruction (without inline implementation)
    
    This option runs the original offline reconstruction (taking *.DAT raw as the input) directly without setting up Gadgetron.
    
    1. **Open:**
        
        `/SENSE_Recon_Demo/Studies/siemensStudies.m`
        
        → Update the file path and raw filename to your local `.dat` file
        
    2. **Run:**
        
        `/SENSE_Recon_Demo/runDevelopment.m`
        
    - **Output:**
        - `x.nii.gz`: magnitude image
        - `xPh.nii.gz`: phase image
- ▶ Offline Test of the Inline Version
    
    This simulates the full Gadgetron-based workflow locally.
    
    **🔧 Prerequisites**
    
    Make sure you’ve completed:
    
    - [Section 1.1] Gadgetron client installation
    - [Section 1.2] MATLAB environment setup
    
    🧪 **Steps**
    
    1. **Convert raw data to ISMRMRD format**
        
        ```bash
        siemens_to_ismrmrd \
          -f raw/RAW_SWI_forSENSE_integratedACS.dat \
          -o MRD_input/input_SWI_SENSE_demo.h5 -z 2 \
          --user-stylesheet ParameterMap/IsmrmrdParameterMap_Siemens_NX_general.xsl \
          --user-map ParameterMap/IsmrmrdParameterMap_Siemens_NX_general.xml -X
        ```
        
    2. **Edit the configuration file**
        - Open `Framework_config.xml`
        - Under `<Component name="SENSE_ACS">`, update paths for:
            - `data_saved_path`
            - `logFile`:  the GPU_status_log.txt should be provided which fits your own situation (see a demo in /log/GPU_status_log.txt)
            - `support_func_path`
    3. **Copy handler scripts to the repo root**
        
        From `matlab_handle_archive/SENSE/` copy:
        
        - `handle_connection_sense_acs.m`
        - `handle_connection_background_sense_acs.m`
    4. **Run**
        1. with Debug mode (interactive MATLAB) - details see Section 1.3
            1. Start Gadgetron in a terminal:
                
                ```bash
                conda activate gadgetron
                gadgetron
                
                ```
                
            2. In MATLAB command window, run:
                
                ```matlab
                gadgetron.external.listen(23200, @handle_connection_sense_acs)
                ```
                
            3. In a second terminal, trigger the reconstruction:
                
                ```bash
                gadgetron_ismrmrd_client \
                  -f MRD_input/input_SWI_SENSE_demo.h5 \
                  -C config/Config_test_Bucket_general.xml
                ```
                

### AlignSENSE reconstruction

<aside>
💽

Data: 

- MPRAGE with separate ACS lines: RAW_T1_MPRAGE_forAlignSENSE_separateACS.dat
- SWI (with small FOV) with separate ACS lines and aligned external reference scan (with large FOV)
    - SWI: RAW_SWI_forAlignSENSE_smallFOV_separateACS.dat
    - external reference: RAW_external_REF_forAlignSENSE_alignedSWIsmallFOV.dat

Code: `/AlignSENSE_Recon_Demo`

</aside>

<img width="970" height="491" alt="image" src="https://github.com/user-attachments/assets/719afe6a-5fc6-4562-8527-c24a7f810433" />

T1 MPRAGE images reconstructed by the provided AlignSENSE reconstruction demo: (A) without motion correction (Aq image); (B) with motion correction (Di image).

<img width="882" height="628" alt="image" src="https://github.com/user-attachments/assets/0ff7c062-e6c5-4d6b-ade8-226c9f546d58" />

First echo images of the SWI sequences reconstructed by the provided AlignSENSE reconstruction demo. Since the small FOV of the sequence, the head was not fully covered at the left edge. Although all images reconstructed to a larger FOV, the images reconstructed with ACS lines for coil sensitivity map estimation (A without MoCo and B with MoCo) has clearly wrapping artifact, while it recovered by using external reference scan with larger FOV for coil sensitivity map estimation (C without MoCo and D with MoCo). 

- ▶ Offline reconstruction with ACS line for coil sensitivity map estimation (demo: MPRAGE)
    
    This option runs the original offline reconstruction (taking *.DAT raw as the input) directly without setting up Gadgetron.
    
    1. **Open:**
        
        `/AlignSENSE_Recon_Demo/Studies/StudyNames.m`
        
        → Update the file path and raw filename to your local `.dat` file
        
    2. **Run:**
        
        `/AlignSENSE_Recon_Demo/reconScript.m` 
        
        set `seq_type = 'mprage';`
        
    - **Output:**
        - subfolder `An-Ve` within the folder of raw saved
            - `Aq_MotCorr_Con1`: magnitude image without motion correction
            - `Aq_MotCorr_ConPh1`: phase image without motion correction
            - `Di_MotCorr_Con1`: magnitude image after motion correction
            - `Di_MotCorr_ConPh1`: phase image after motion correction
- ▶ Offline reconstruction with ACS line for coil sensitivity map estimation (demo: SWI with small FOV)
    
    This option runs the original offline reconstruction (taking *.DAT raw as the input) directly without setting up Gadgetron.
    
    The routine will be all the same as the demo with MPRAGE except in step 2 set `seq_type = 'mege';` instead of `'mprage'` within `/AlignSENSE_Recon_Demo/reconScript.m` 
    
- ▶ Offline Test of the Inline Version with ACS line for coil sensitivity map estimation (demo: MPRAGE or SWI with small FOV)
    
    This simulates the full Gadgetron-based workflow locally.
    
    **🔧 Prerequisites**
    
    Make sure you’ve completed:
    
    - [Section 1.1] Gadgetron client installation
    - [Section 1.2] MATLAB environment setup
    
    🧪 **Steps**
    
    1. **Convert raw data to ISMRMRD format**
        
        ```bash
        # MPRAGE
        siemens_to_ismrmrd \
          -f raw/RAW_T1_MPRAGE_forAlignSENSE_seperateACS.dat \
          -o MRD_input/input_mprage_alignsense_demo.h5 -z 2 \
          --user-stylesheet ParameterMap/IsmrmrdParameterMap_Siemens_NX_general.xsl \
          --user-map ParameterMap/IsmrmrdParameterMap_Siemens_NX_general.xml -X
          
        # SWI
        siemens_to_ismrmrd \
          -f raw/RAW_SWI_forAlignSENSE_smallFOV_seperateACS.dat \
          -o MRD_input/input_swi_alignsense_demo.h5 -z 2 \
          --user-stylesheet ParameterMap/IsmrmrdParameterMap_Siemens_NX_general.xsl \
          --user-map ParameterMap/IsmrmrdParameterMap_Siemens_NX_general.xml -X
        ```
        
    2. **Edit the configuration file**
        - Open `Framework_config.xml`
        - Under `<Component name="AlignSENSE_ACS">`, update paths for:
            - `data_saved_path`
            - `logFile`:  the GPU_status_log.txt should be provided which fits your own situation (see a demo in /log/GPU_status_log.txt)
            - `support_func_path`
    3. **Copy handler scripts to the repo root**
        
        From `matlab_handle_archive/AlignSENSE/` copy:
        
        - `handle_connection_alignsense_acs.m`
        - `handle_connection_background_alignsense_acs.m`
    4. **Run**
        1. with Debug mode (interactive MATLAB) - details see Section 1.3
            1. Start Gadgetron in a terminal:
                
                ```bash
                conda activate gadgetron
                gadgetron
                ```
                
            2. In MATLAB command window, run:
                
                ```matlab
                gadgetron.external.listen(23200, @handle_connection_alignsense_acs)
                ```
                
            3. In a second terminal, trigger the reconstruction:
                
                ```bash
                # for MPRAGE
                gadgetron_ismrmrd_client \
                  -f MRD_input/input_mprage_alignsense_demo.h5 \
                  -C config/Config_test_Bucket_general_ROOSrmv.xml
                  
                # for SWI
                gadgetron_ismrmrd_client \
                  -f MRD_input/input_mprage_alignsense_demo.h5 \
                  -C config/Config_test_Bucket_general_ROOSrmv.xml
                ```
                
- ▶ Offline Test of the Inline Version with external reference scan for coil sensitivity map estimation (demo: SWI with small FOV with external REF)
    
    This simulates the full Gadgetron-based workflow locally.
    
    **🔧 Prerequisites**
    
    Make sure you’ve completed:
    
    - [Section 1.1] Gadgetron client installation
    - [Section 1.2] MATLAB environment setup
    
    🧪 **Steps**
    
    1. **Convert raw data to ISMRMRD format**
        
        ```bash
        # external REF
        siemens_to_ismrmrd \
          -f raw/RAW_external_REF_forAlignSENSE_alignedSWIsmallFOV.dat \
          -o MRD_input/input_exterREF_alignsense_demo.h5 -z 2 \
          --user-stylesheet ParameterMap/IsmrmrdParameterMap_Siemens_NX_general.xsl \
          --user-map ParameterMap/IsmrmrdParameterMap_Siemens_NX_general.xml -X
          
        # SWI
        siemens_to_ismrmrd \
          -f raw/RAW_SWI_forAlignSENSE_smallFOV_seperateACS.dat \
          -o MRD_input/input_swi_alignsense_demo.h5 -z 2 \
          --user-stylesheet ParameterMap/IsmrmrdParameterMap_Siemens_NX_general.xsl \
          --user-map ParameterMap/IsmrmrdParameterMap_Siemens_NX_general.xml -X
        ```
        
    2. **Edit the configuration file**
        - Open `Framework_config.xml`
        - Under `<Component name="AlignSENSE_exterREF">`, update paths for:
            - `data_saved_path`
            - `logFile`:  the GPU_status_log.txt should be provided which fits your own situation (see a demo in /log/GPU_status_log.txt)
            - `support_func_path`
    3. **Copy handler scripts to the repo root**
        
        From `matlab_handle_archive/AlignSENSE/` copy:
        
        - for external REF processing: using external reference scan to estimate the coil sensitivity map
            - `handle_connection_exterREF.m`
            - `handle_connection_background_exterREF_ESPIRIT.m`
        - for AlignSENSE reconstruction, using pre-computed coil sensitivity map from another scan
            - `handle_connection_alignsense_exterREF.m`
            - `handle_connection_background_alignsense_exterREF.m`
    4. **Run**
        1. with Debug mode (interactive MATLAB) - details see Section 1.3
            1. Start Gadgetron in a terminal:
                
                ```bash
                conda activate gadgetron
                gadgetron
                ```
                
            2. First, use external reference scan to provide the coil sensitivity map
                - In MATLAB command window, run:
                    
                    ```matlab
                    gadgetron.external.listen(23200, @handle_connection_exterREF)
                    ```
                    
                - In a second terminal, trigger the reconstruction:
                    
                    ```bash
                    gadgetron_ismrmrd_client \
                      -f MRD_input/input_exterREF_alignsense_demo.h5 \
                      -C config/Config_test_Bucket_general.xml
                    ```
                    
            3. Second, after the coil sensitivity map was generated, run the alignSENSE reconstruction, which will load the pre-computed coil sensitivity map for reconstruction 
                1. In MATLAB command window, run:
                    
                    ```matlab
                    gadgetron.external.listen(23200, @handle_connection_alignsense_exterREF)
                    ```
                    
                - In a second terminal, trigger the reconstruction:
                    
                    ```bash
                    gadgetron_ismrmrd_client \
                      -f MRD_input/input_exterREF_alignsense_demo.h5 \
                      -C config/Config_test_Bucket_general_ROOSrmv.xml
                    ```
                    

### radial NUFFT reconstruction

<aside>
💽

Data: multi-echo GRE sequence for Sodium imaging with radial trajectory: RAW_radial_multiechoGRE_Sodium_invivo.dat

Code: `/radial_NUFFT_Demo`

</aside>

<img width="934" height="640" alt="image" src="https://github.com/user-attachments/assets/6da05679-862f-4773-ae57-1aa79fc6a68e" />

Demo results for NUFFT reconstruction with a radial multi-echo Sodium imaging sequence. A-C, first echo; D-F, second echo. 

- ▶ Offline NUFFT reconstruction (demo: multi-echo GRE sequence for sodium imaging with radial trajectory)
    
    This option runs the original offline reconstruction (taking *.DAT raw as the input) directly without setting up Gadgetron.
    
    1. **Install dependencies:**
    Finufft (https://github.com/flatironinstitute/finufft): uses Matlab executable (mex) for non-uniform Fourier transform.
    2. **Open:**
        
        `/radial_NUFFT_Demo/raidal_NUFFT_recon.m`
        
        → Update the file path and raw filename to your local `.dat` file
        
    3. **Run:**
        
        `/AlignSENSE_Recon_Demo/radial_NUFFT_recon.m` 
        
    - **Output:**
        - subfolder `out2` (or the path that you set for the parameter `settings.out_dir` within `radial_NUFFT_recon.m`) within the folder of raw saved
            - `arrayimg1_sos`: the reconstructed images using sum-of-square for coil combination
- ▶ Offline Test of the Inline Version of NUFFT reconstruction (same demo dataset as above)
    
    This simulates the full Gadgetron-based workflow locally.
    
    **🔧 Prerequisites**
    
    Make sure you’ve completed:
    
    - [Section 1.1] Gadgetron client installation
    - [Section 1.2] MATLAB environment setup
    
    🧪 **Steps**
    
    1. **Convert raw data to ISMRMRD format**
        
        ```bash
        siemens_to_ismrmrd \
          -f raw/RAW_radial_multiechoGRE_Sodium_invivo.dat \
          -o MRD_input/input_radial_demo.h5 -z 1 \
          --user-stylesheet ParameterMap/IsmrmrdParameterMap_Siemens_NX_general.xsl \
          --user-map ParameterMap/IsmrmrdParameterMap_Siemens_NX_general.xml -X
        ```
        
    2. **Edit the configuration file**
        - Open `Framework_config.xml`
        - Under `<Component name="NUFFT_radial">`, update paths for:
            - `data_saved_path`
            - `logFile`:  the GPU_status_log.txt should be provided which fits your own situation (see a demo in /log/GPU_status_log.txt)
            - `support_func_path`
    3. **Copy handler scripts to the repo root**
        
        From `matlab_handle_archive/NUFFT_radial/` copy:
        
        - `handle_connection_radial.m`
        - `handle_connection_background_nufft_radial.m`
    4. **Run**
        1. with Debug mode (interactive MATLAB) - details see Section 1.3
            1. Start Gadgetron in a terminal:
                
                ```bash
                conda activate gadgetron
                gadgetron
                ```
                
            2. In MATLAB command window, run:
                
                ```matlab
                gadgetron.external.listen(23200, @handle_connection_radial)
                ```
                
            3. In a second terminal, trigger the reconstruction:
                
                ```bash
                gadgetron_ismrmrd_client \
                  -f MRD_input/input_radial_demo.h5 \
                  -C config/Config_test_Bucket_radial.xml
                ```
                