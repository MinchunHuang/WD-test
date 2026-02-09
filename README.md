WITH latest_data AS (
  SELECT *
  FROM auofab.uled_yield.mf_l4a_b_uled_color_coordinates_wavelength_at_deltae_raw a
  WHERE SHEET_ID = 'EL05N32F70T1433'
    AND COLOR IN ('R0G255B0', 'R255G0B0', 'R0G0B255')
    AND POSITION_CODE IN ("1'1","1'4","1'7","2'1","3'1","2'4","3'4","2'7","3'7") 
    AND LM_TIME = (
      SELECT MAX(LM_TIME)
      FROM auofab.uled_yield.mf_l4a_b_uled_color_coordinates_wavelength_at_deltae_raw
      WHERE SHEET_ID = a.SHEET_ID
    )
),
R_AVG AS (
  SELECT SHEET_ID,
  ROUND(AVG(CASE WHEN COLOR = 'R255G0B0' AND POSITION_CODE IN ("1'1","1'4","1'7") THEN WL_nm END), 2) AS R_left_AVG,
  ROUND(AVG(CASE WHEN COLOR = 'R255G0B0' AND POSITION_CODE IN ("2'1","2'4","2'7") THEN WL_nm END), 2) AS R_center_AVG,
  ROUND(AVG(CASE WHEN COLOR = 'R255G0B0' AND POSITION_CODE IN ("3'1","3'4","3'7") THEN WL_nm END), 2) AS R_right_AVG
  FROM auofab.uled_yield.mf_l4a_b_uled_color_coordinates_wavelength_at_deltae_raw a
  WHERE SHEET_ID = 'EL05N32F70T1433'
    AND COLOR IN ('R255G0B0')
    AND POSITION_CODE IN ("1'1","1'4","1'7","2'1","3'1","2'4","3'4","2'7","3'7") 
    AND LM_TIME = (
      SELECT MAX(LM_TIME)
      FROM auofab.uled_yield.mf_l4a_b_uled_color_coordinates_wavelength_at_deltae_raw
      WHERE SHEET_ID = a.SHEET_ID
    )
    GROUP BY SHEET_ID
),
G_AVG AS (
  SELECT SHEET_ID,
  ROUND(AVG(CASE WHEN COLOR = 'R0G255B0' AND POSITION_CODE IN ("1'1","1'4","1'7") THEN WL_nm END), 2) AS G_left_AVG,
  ROUND(AVG(CASE WHEN COLOR = 'R0G255B0' AND POSITION_CODE IN ("2'1","2'4","2'7") THEN WL_nm END), 2) AS G_center_AVG,
  ROUND(AVG(CASE WHEN COLOR = 'R0G255B0' AND POSITION_CODE IN ("3'1","3'4","3'7") THEN WL_nm END), 2) AS G_right_AVG
  FROM auofab.uled_yield.mf_l4a_b_uled_color_coordinates_wavelength_at_deltae_raw a
  WHERE SHEET_ID = 'EL05N32F70T1433'
    AND COLOR IN ('R0G255B0')
    AND POSITION_CODE IN ("1'1","1'4","1'7","2'1","3'1","2'4","3'4","2'7","3'7") 
    AND LM_TIME = (
      SELECT MAX(LM_TIME)
      FROM auofab.uled_yield.mf_l4a_b_uled_color_coordinates_wavelength_at_deltae_raw
      WHERE SHEET_ID = a.SHEET_ID
    )
     GROUP BY SHEET_ID
),
B_AVG AS (
  SELECT SHEET_ID,
  ROUND(AVG(CASE WHEN COLOR = 'R0G0B255' AND POSITION_CODE IN ("1'1","1'4","1'7") THEN WL_nm END), 2) AS B_left_AVG,
  ROUND(AVG(CASE WHEN COLOR = 'R0G0B255' AND POSITION_CODE IN ("2'1","2'4","2'7") THEN WL_nm END), 2) AS B_center_AVG,
  ROUND(AVG(CASE WHEN COLOR = 'R0G0B255' AND POSITION_CODE IN ("3'1","3'4","3'7") THEN WL_nm END), 2) AS B_right_AVG
  FROM auofab.uled_yield.mf_l4a_b_uled_color_coordinates_wavelength_at_deltae_raw a
  WHERE SHEET_ID = 'EL05N32F70T1433'
    AND COLOR IN ('R0G0B255')
    AND POSITION_CODE IN ("1'1","1'4","1'7","2'1","3'1","2'4","3'4","2'7","3'7") 
    AND LM_TIME = (
      SELECT MAX(LM_TIME)
      FROM auofab.uled_yield.mf_l4a_b_uled_color_coordinates_wavelength_at_deltae_raw
      WHERE SHEET_ID = a.SHEET_ID
    )
     GROUP BY SHEET_ID
)
SELECT
  latest_data.SHEET_ID,
  ROUND(abs(R_AVG.R_left_AVG - R_AVG.R_center_AVG), 5) as R_left_center_diff,
  ROUND(abs(R_AVG.R_center_AVG - R_AVG.R_right_AVG), 5) as R_center_right_diff,
  ROUND(abs(G_AVG.G_left_AVG - G_AVG.G_center_AVG), 5) as G_left_center_diff,
  ROUND(abs(G_AVG.G_center_AVG - G_AVG.G_right_AVG), 5) as G_center_right_diff,
  ROUND(abs(B_AVG.B_left_AVG - B_AVG.B_center_AVG), 5) as B_left_center_diff,
  ROUND(abs(B_AVG.B_center_AVG - B_AVG.B_right_AVG), 5) as B_center_right_diff,
  MAX(CASE WHEN latest_data.COLOR = 'R255G0B0' THEN WL_nm END) AS MAX_R255,
  MIN(CASE WHEN latest_data.COLOR = 'R255G0B0' THEN latest_data.WL_nm END) AS Min_R255,
  ROUND(MAX(CASE WHEN latest_data.COLOR = 'R255G0B0' THEN latest_data.WL_nm END) - MIN(CASE WHEN latest_data.COLOR = 'R255G0B0' THEN latest_data.WL_nm END), 2) AS Diff_R255,
  MAX(CASE WHEN latest_data.COLOR = 'R0G255B0' THEN latest_data.WL_nm END) AS MAX_G255,
  MIN(CASE WHEN latest_data.COLOR = 'R0G255B0' THEN latest_data.WL_nm END) AS Min_G255,
  ROUND(MAX(CASE WHEN latest_data.COLOR = 'R0G255B0' THEN latest_data.WL_nm END) - MIN(CASE WHEN latest_data.COLOR = 'R0G255B0' THEN latest_data.WL_nm END), 2) AS Diff_G255,
  MAX(CASE WHEN latest_data.COLOR = 'R0G0B255' THEN latest_data.WL_nm END) AS MAX_B255,
  MIN(CASE WHEN latest_data.COLOR = 'R0G0B255' THEN latest_data.WL_nm END) AS Min_B255,
  ROUND(MAX(CASE WHEN latest_data.COLOR = 'R0G0B255' THEN latest_data.WL_nm END) - MIN(CASE WHEN latest_data.COLOR = 'R0G0B255' THEN latest_data.WL_nm END), 2) AS Diff_B255
FROM latest_data
LEFT join R_AVG on latest_data.SHEET_ID = R_AVG.SHEET_ID
LEFT join G_AVG on latest_data.SHEET_ID = G_AVG.SHEET_ID
LEFT join B_AVG on latest_data.SHEET_ID = B_AVG.SHEET_ID
GROUP BY 
  latest_data.SHEET_ID, 
  R_AVG.R_left_AVG, 
  R_AVG.R_center_AVG, 
  R_AVG.R_right_AVG, 
  G_AVG.G_left_AVG, 
  G_AVG.G_center_AVG, 
  G_AVG.G_right_AVG, 
  B_AVG.B_left_AVG, 
  B_AVG.B_center_AVG, 
  B_AVG.B_right_AVG
