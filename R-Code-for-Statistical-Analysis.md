
## Set Up
Please note that this analysis requires the 'descriptiveStats' function. This function was used to determine whether groups were parametric so the appropriate analysis could be used.

source('descriptiveStats.R') <br>
survey<-read.csv()


## Variables
Due to the fact that some participants did not submit answers to every question, values had to be manually added to variables in R. As responses must be kept confidential in compliance with our ethics agreement, this is not published on this repository. Five variables were created for each measure in our study, one for each of the  four groups and one for the population.

## T-tests
T-tests (or their non-parametric equivalent) were used to compare each group to the population. The tests were two-tailed, allowing us to determine the direction of any significant differences in their distributions.

**Group 1- Hourly CEs (n=20)**

wilcox.test(emp_month_1, emp_month)  <br>
wilcox.test(osm_hrs_1, osm_hrs) <br>
t.test(total_emp_month_1,total_emp_month) <br>

wilcox.test(edit_admin_w_1, edit_admin_w) <br>
t.test(edit_amen_w_1, edit_amen_w) <br>
t.test(edit_build_w_1, edit_build_w) <br>
wilcox.test(edit_road_w_1, edit_road_w) <br>
wilcox.test(edit_nature_w_1, edit_nature_w) <br>
t.test(edit_route_w_1, edit_route_w) <br>
t.test(edit_score_w_1, edit_score_w) <br>

wilcox.test(create_admin_w_1, create_admin_w) <br>
wilcox.test(create_amen_w_1, create_amen_w) <br>
t.test(create_build_w_1, create_build_w) <br>
wilcox.test(create_road_w_1, create_road_w) <br>
wilcox.test(create_nature_w_1, create_nature_w) <br>
t.test(create_route_w_1, create_route_w) <br>
t.test(create_score_w_1, create_score_w) <br>

wilcox.test(sat_img_1, sat_img) <br>
t.test(ai_map_1, ai_map) <br>
wilcox.test(photomap_1,photomap) <br>
t.test(existing_feat_1, existing_feat) <br>
wilcox.test(maproulette_1, maproulette) <br>
wilcox.test(gps_trace_1, gps_trace) <br>
wilcox.test(prop_img_1, prop_img) <br>
t.test(technique_score_1,technique_score) <br>

wilcox.test(validate_feat_1, validate_feat) <br>
wilcox.test(validate_team_1, validate_team) <br>
wilcox.test(fix_shape_1, fix_shape) <br>
wilcox.test(fix_attribute_1, fix_attribute) <br>
t.test(activities_score_1, activities_score) <br>

t.test(instruction_1, instruction) <br>
wilcox.test(meeting_1, meeting) <br>
t.test(new_task_1, new_task) <br>
wilcox.test(workplace_score_1, workplace_score) <br>

wilcox.test(osm_day_1,osm_day) <br>

wilcox.test(edit_admin_h_1, edit_admin_h) <br>
t.test(edit_amen_h_1, edit_amen_h) <br>
t.test(edit_build_h_1, edit_build_h) <br>
t.test(edit_road_h_1, edit_road_h) <br>
t.test(edit_nature_h_1,edit_nature_h) <br>
wilcox.test(edit_route_h_1, edit_route_h) <br>
t.test(edit_score_h_1, edit_score_h) <br>

wilcox.test(create_admin_h_1, create_admin_h) <br>
t.test(create_amen_h_1, create_amen_h)  <br>
t.test(create_build_h_1, create_build_h) <br>
t.test(create_road_h_1, create_road_h) <br>
t.test(create_nature_h_1, create_nature_h) <br>
wilcox.test(create_route_h_1, create_route_h) <br>
t.test(create_score_h_1, create_score_h)  <br>

wilcox.test(osm_job_1, osm_job) <br>
wilcox.test(contribute_open_1, contribute_open) <br>
wilcox.test(local_data_1, local_data) <br>
wilcox.test(learn_geo_1, learn_geo) <br>
wilcox.test(build_skill_1, build_skill) <br>
t.test(build_cv_1, build_cv) <br>
t.test(global_data_1, global_data) <br>
t.test(motivation_score_1, motivation_score) <br>

t.test(mapathon_p_1, mapathon_p) <br>
t.test(mapathon_o_1, mapathon_o) <br>
wilcox.test(sotm_r_1, sotm_r) <br>
wilcox.test(sotm_g_1, sotm_g) <br>
wilcox.test(osm_email_1, osm_email) <br>
wilcox.test(osm_forum_1, osm_forum) <br>
wilcox.test(osm_mail_1, osm_mail) <br>
wilcox.test(osm_chat_1, osm_chat)  <br>
wilcox.test(osm_chat_1, osm_chat, alternative = 'less')  <br>
wilcox.test(osm_communicate_1, osm_communicate) <br>
wilcox.test(community_score_1, community_score) <br>

t.test(continue_osm_1, continue_osm) <br>
t.test(continue_map_1, continue_map) <br>
t.test(learn_skills_1, learn_skills) <br>
wilcox.test(coworkers_1, coworkers) <br>
t.test(career_osm_1, career_osm) <br>
t.test(active_community_1, active_community) <br>
t.test(satisfaction_score_1, satisfaction_score) <br>

**Group 2- Annaul CEs (n=2)**

wilcox.test(emp_month_2, emp_month)  <br>
wilcox.test(osm_hrs_2, osm_hrs) <br>
t.test(total_emp_month_2,total_emp_month) <br>

wilcox.test(edit_admin_w_2, edit_admin_w) <br>
t.test(edit_amen_w_2, edit_amen_w) <br>
t.test(edit_build_w_2, edit_build_w) <br>
wilcox.test(edit_road_w_2, edit_road_w) <br>
wilcox.test(edit_nature_w_2, edit_nature_w) <br>
t.test(edit_route_w_2, edit_route_w) <br>
t.test(edit_score_w_2, edit_score_w) <br>

wilcox.test(create_admin_w_2, create_admin_w) <br>
wilcox.test(create_amen_w_2, create_amen_w) <br>
t.test(create_build_w_2, create_build_w) <br>
wilcox.test(create_road_w_2, create_road_w) <br>
wilcox.test(create_nature_w_2, create_nature_w) <br>
t.test(create_route_w_2, create_route_w) <br>
t.test(create_score_w_2, create_score_w) <br>

wilcox.test(sat_img_2, sat_img) <br>
t.test(ai_map_2, ai_map) <br>
wilcox.test(photomap_2,photomap) <br>
t.test(existing_feat_2, existing_feat)v
wilcox.test(maproulette_2, maproulette) <br>
wilcox.test(gps_trace_2, gps_trace) <br>
wilcox.test(prop_img_2, prop_img) <br>
t.test(technique_score_2,technique_score) <br>

wilcox.test(validate_feat_2, validate_feat) <br>
wilcox.test(validate_team_2, validate_team) <br>
wilcox.test(fix_shape_2, fix_shape) <br>
wilcox.test(fix_attribute_2, fix_attribute) <br>
t.test(activities_score_2, activities_score) <br>

t.test(instruction_2, instruction) <br>
wilcox.test(meeting_2, meeting) <br>
t.test(new_task_2, new_task) <br>
wilcox.test(workplace_score_2, workplace_score) <br>

wilcox.test(osm_day_2,osm_day) <br>

wilcox.test(edit_admin_h_2, edit_admin_h) <br>
t.test(edit_amen_h_2, edit_amen_h)  <br>
t.test(edit_build_h_2, edit_build_h) <br>
t.test(edit_road_h_2, edit_road_h)  <br>
t.test(edit_nature_h_2,edit_nature_h) <br>
wilcox.test(edit_route_h_2, edit_route_h) <br>
t.test(edit_score_h_2, edit_score_h) <br>

wilcox.test(create_admin_h_2, create_admin_h) <br>
t.test(create_amen_h_2, create_amen_h)  <br>
t.test(create_build_h_2, create_build_h) <br>
t.test(create_road_h_2, create_road_h) <br>
t.test(create_nature_h_2, create_nature_h) <br>
wilcox.test(create_route_h_2, create_route_h) <br>
t.test(create_score_h_2, create_score_h)  <br>

wilcox.test(osm_job_2, osm_job) <br>
wilcox.test(contribute_open_2, contribute_open) <br>
wilcox.test(local_data_2, local_data) <br>
wilcox.test(learn_geo_2, learn_geo)  <br>
wilcox.test(learn_geo_2, learn_geo, alternative = "less")  <br>
wilcox.test(build_skill_2, build_skill)  <br>
wilcox.test(build_skill_2, build_skill, alternative = 'less')  <br>
t.test(build_cv_2, build_cv) <br>
t.test(global_data_2, global_data) <br>
t.test(motivation_score_2, motivation_score) <br>

t.test(mapathon_p_2, mapathon_p) <br>
t.test(mapathon_o_2, mapathon_o) <br>
wilcox.test(sotm_r_2, sotm_r)  <br>
wilcox.test(sotm_g_2, sotm_g)  <br>
wilcox.test(sotm_g_2, sotm_g, alternative = 'greater')  <br>
wilcox.test(osm_email_2, osm_email) <br>
wilcox.test(osm_forum_2, osm_forum) <br>
wilcox.test(osm_mail_2, osm_mail) <br>
wilcox.test(osm_chat_2, osm_chat)  <br>
wilcox.test(osm_communicate_2, osm_communicate) <br>
wilcox.test(community_score_2, community_score) <br>

t.test(continue_osm_2, continue_osm) <br>
t.test(continue_map_2, continue_map) <br>
t.test(learn_skills_2, learn_skills)  <br>
wilcox.test(coworkers_2, coworkers) <br>
t.test(career_osm_2, career_osm)  <br>
t.test(active_community_2, active_community) <br>
t.test(satisfaction_score_2, satisfaction_score) <br>

**Group 3- Veteran CEs (n=16)**

wilcox.test(emp_month_3, emp_month)  <br>
wilcox.test(osm_hrs_3, osm_hrs) <br>
t.test(total_emp_month_3,total_emp_month) <br>

wilcox.test(edit_admin_w_3, edit_admin_w) <br>
t.test(edit_amen_w_3, edit_amen_w) <br>
t.test(edit_build_w_3, edit_build_w) <br>
wilcox.test(edit_road_w_3, edit_road_w) <br>
wilcox.test(edit_nature_w_3, edit_nature_w) <br>
t.test(edit_route_w_3, edit_route_w) <br>
t.test(edit_score_w_3, edit_score_w) <br>

wilcox.test(create_admin_w_3, create_admin_w) <br>
wilcox.test(create_amen_w_3, create_amen_w) <br>
t.test(create_build_w_3, create_build_w) <br>
wilcox.test(create_road_w_3, create_road_w) <br>
wilcox.test(create_nature_w_3, create_nature_w) <br>
t.test(create_route_w_3, create_route_w) <br>
t.test(create_score_w_3, create_score_w) <br>

wilcox.test(sat_img_3, sat_img) <br>
t.test(ai_map_3, ai_map) <br>
wilcox.test(photomap_3,photomap) <br>
t.test(existing_feat_3, existing_feat) <br>
wilcox.test(maproulette_3, maproulette) <br>
wilcox.test(gps_trace_3, gps_trace) <br>
wilcox.test(prop_img_3, prop_img) <br>
t.test(technique_score_3,technique_score) <br>

wilcox.test(validate_feat_3, validate_feat) <br>
wilcox.test(validate_team_3, validate_team) <br>
wilcox.test(fix_shape_3, fix_shape) <br>
wilcox.test(fix_attribute_3, fix_attribute) <br>
t.test(activities_score_3, activities_score) <br>

t.test(instruction_3, instruction) <br>
wilcox.test(meeting_3, meeting) <br>
t.test(new_task_3, new_task) <br>
wilcox.test(workplace_score_3, workplace_score) <br>

wilcox.test(osm_day_3,osm_day) <br>

wilcox.test(edit_admin_h_3, edit_admin_h) <br>
t.test(edit_amen_h_3, edit_amen_h) <br>
t.test(edit_build_h_3, edit_build_h) <br>
t.test(edit_road_h_3, edit_road_h) <br>
t.test(edit_nature_h_3,edit_nature_h) <br>
wilcox.test(edit_route_h_3, edit_route_h) <br>
t.test(edit_score_h_3, edit_score_h) <br>

wilcox.test(create_admin_h_3, create_admin_h) <br>
t.test(create_amen_h_3, create_amen_h)  <br>
t.test(create_build_h_3, create_build_h) <br>
t.test(create_road_h_3, create_road_h) <br>
t.test(create_nature_h_3, create_nature_h) <br>
wilcox.test(create_route_h_3, create_route_h) <br>
t.test(create_score_h_3, create_score_h)  <br>

wilcox.test(osm_job_3, osm_job) <br>
wilcox.test(contribute_open_3, contribute_open) <br>
wilcox.test(local_data_3, local_data) <br>
wilcox.test(learn_geo_3, learn_geo) <br>
wilcox.test(build_skill_3, build_skill) <br>
t.test(build_cv_3, build_cv) <br>
t.test(global_data_3, global_data) <br>
t.test(motivation_score_3, motivation_score) <br>

t.test(mapathon_p_3, mapathon_p) <br>
t.test(mapathon_o_3, mapathon_o) <br>
wilcox.test(sotm_r_3, sotm_r)  <br>
wilcox.test(sotm_r_3, sotm_r, alternative = 'greater')  <br>
wilcox.test(sotm_g_3, sotm_g) <br>
wilcox.test(osm_email_3, osm_email) <br>
wilcox.test(osm_forum_3, osm_forum) <br>
wilcox.test(osm_mail_3, osm_mail) <br>
wilcox.test(osm_chat_3, osm_chat)  <br>
wilcox.test(osm_chat_3, osm_chat, alternative = 'greater')  <br>
wilcox.test(osm_communicate_3, osm_communicate) <br>
wilcox.test(community_score_3, community_score)  <br>

t.test(continue_osm_3, continue_osm) <br>
t.test(continue_map_3, continue_map) <br>
t.test(learn_skills_3, learn_skills) <br>
wilcox.test(coworkers_3, coworkers) <br>
t.test(career_osm_3, career_osm) <br>
t.test(active_community_3, active_community) <br>
t.test(satisfaction_score_3, satisfaction_score) <br>

**Group 4- Local CEs (n=10)**

wilcox.test(emp_month_4, emp_month)  <br>
wilcox.test(osm_hrs_4, osm_hrs) <br>
t.test(total_emp_month_4,total_emp_month) #not enough sample values <br>

wilcox.test(edit_admin_w_4, edit_admin_w) <br>
t.test(edit_amen_w_4, edit_amen_w) <br>
t.test(edit_build_w_4, edit_build_w) <br>
wilcox.test(edit_road_w_4, edit_road_w) <br>
wilcox.test(edit_nature_w_4, edit_nature_w)  <br>
wilcox.test(edit_nature_w_4, edit_nature_w, alternative = 'less')  <br>
t.test(edit_route_w_4, edit_route_w) <br>
t.test(edit_score_w_4, edit_score_w) <br>

wilcox.test(create_admin_w_4, create_admin_w) <br>
wilcox.test(create_amen_w_4, create_amen_w) <br>
t.test(create_build_w_4, create_build_w) <br>
wilcox.test(create_road_w_4, create_road_w) <br>
wilcox.test(create_nature_w_4, create_nature_w) <br>
t.test(create_route_w_4, create_route_w) <br>
t.test(create_score_w_4, create_score_w) <br>

wilcox.test(sat_img_4, sat_img) <br>
t.test(ai_map_4, ai_map) <br>
wilcox.test(photomap_4,photomap) <br>
t.test(existing_feat_4, existing_feat) <br>
wilcox.test(maproulette_4, maproulette) <br>
wilcox.test(gps_trace_4, gps_trace) <br>
wilcox.test(prop_img_4, prop_img) <br>
t.test(technique_score_4,technique_score) <br>

wilcox.test(validate_feat_4, validate_feat) <br>
wilcox.test(validate_team_4, validate_team) <br>
wilcox.test(fix_shape_4, fix_shape) <br>
wilcox.test(fix_attribute_4, fix_attribute) <br>
t.test(activities_score_4, activities_score) <br>

t.test(instruction_4, instruction) <br>
wilcox.test(meeting_4, meeting) <br>
t.test(new_task_4, new_task) <br>
wilcox.test(workplace_score_4, workplace_score) <br>

wilcox.test(osm_day_4,osm_day) <br>

wilcox.test(edit_admin_h_4, edit_admin_h) <br>
t.test(edit_amen_h_4, edit_amen_h) <br>
t.test(edit_build_h_4, edit_build_h) <br>
t.test(edit_road_h_4, edit_road_h) <br>
t.test(edit_nature_h_4,edit_nature_h) <br>
wilcox.test(edit_route_h_4, edit_route_h) <br> 
t.test(edit_score_h_4, edit_score_h) <br>

wilcox.test(create_admin_h_4, create_admin_h) <br>
t.test(create_amen_h_4, create_amen_h)  <br>
t.test(create_build_h_4, create_build_h) <br>
t.test(create_road_h_4, create_road_h) <br>
t.test(create_nature_h_4, create_nature_h) <br>
wilcox.test(create_route_h_4, create_route_h) <br>
t.test(create_score_h_4, create_score_h)  <br>

wilcox.test(osm_job_4, osm_job) <br>
wilcox.test(contribute_open_4, contribute_open) <br>
wilcox.test(local_data_4, local_data) <br>
wilcox.test(learn_geo_4, learn_geo) <br>
wilcox.test(build_skill_4, build_skill) <br>
t.test(build_cv_4, build_cv) <br>
t.test(global_data_4, global_data) <br>
t.test(motivation_score_4, motivation_score) <br>

t.test(mapathon_p_4, mapathon_p) <br>
t.test(mapathon_o_4, mapathon_o) <br>
wilcox.test(sotm_r_4, sotm_r) <br>
wilcox.test(sotm_g_4, sotm_g) <br>
wilcox.test(osm_email_4, osm_email) <br>
wilcox.test(osm_forum_4, osm_forum) <br>
wilcox.test(osm_mail_4, osm_mail) <br>
wilcox.test(osm_chat_4, osm_chat)  <br>
wilcox.test(osm_communicate_4, osm_communicate) <br>
wilcox.test(community_score_4, community_score) <br>

t.test(continue_osm_4, continue_osm)  <br>
t.test(continue_map_4, continue_map) <br>
t.test(learn_skills_4, learn_skills) <br>
wilcox.test(coworkers_4, coworkers) <br>
t.test(career_osm_4, career_osm) <br>
t.test(active_community_4, active_community) <br>
t.test(satisfaction_score_4, satisfaction_score) <br>


## ANOVA 
ANOVA (or its non-parametric equivalent) was used to find any significant differences between the 4 groups. 

emp_month_aov <- aov(survey_group$Employment.months ~ factor(survey_group$Group), data = survey_group)  <br>
summary(emp_month_aov)

osm_hrs_aov <-aov(survey_group$OSM.hours~ factor(survey_group$Group), data = survey_group) <br>
summary(osm_hrs_aov)

total_emp_month_aov <-aov(survey_group$Total.Employment.months~ factor(survey_group$Group), data = survey_group) <br>
summary(total_emp_month_aov)

edit_amen_w_aov <-aov(survey_group$Edit.Amenity.W~ factor(survey_group$Group), data = survey_group) <br>
summary(edit_amen_w_aov)

edit_build_w_aov <-aov(survey_group$Edit.Building.W~ factor(survey_group$Group), data = survey_group) <br>
summary(edit_build_w_aov)

edit_road_w_aov <-aov(survey_group$Edit.Road.W~ factor(survey_group$Group), data = survey_group) <br>
summary(edit_road_w_aov) 

edit_route_w_aov <-aov(survey_group$Edit.Routes.W~ factor(survey_group$Group), data = survey_group) <br>
summary(edit_route_w_aov)

edit_score_w_aov <-aov(survey_group$Edit.W.score~ factor(survey_group$Group), data = survey_group) <br>
summary(edit_score_w_aov)

create_build_w_aov <-aov(survey_group$Create.Building.W~ factor(survey_group$Group), data = survey_group) <br>
summary(create_build_w_aov)

create_road_w_aov <-aov(survey_group$Create.Road.W~ factor(survey_group$Group), data = survey_group) <br>
summary(create_road_w_aov)

create_route_w_aov <-aov(survey_group$Create.Routes.W~ factor(survey_group$Group), data = survey_group) <br>
summary(create_route_w_aov)

create_score_w_aov <-aov(survey_group$Create.W.score~ factor(survey_group$Group), data = survey_group) <br>
summary(create_score_w_aov)

sat_img_aov <-aov(survey_group$Satellite.Imagery~ factor(survey_group$Group), data = survey_group) <br>
summary(sat_img_aov)

ai_map_aov <-aov(survey_group$AI.mapping~ factor(survey_group$Group), data = survey_group) <br>
summary(ai_map_aov)

existing_feat_aov <-aov(survey_group$Adding.to.existing.features~ factor(survey_group$Group), data = survey_group) <br>
summary(existing_feat_aov)

maproulette_aov <-aov(survey_group$MapRoulette~ factor(survey_group$Group), data = survey_group) <br>
summary(maproulette_aov)

technique_score_aov <-aov(survey_group$Technique.Score~ factor(survey_group$Group), data = survey_group) <br>
summary(technique_score_aov)

validate_team_aov <-aov(survey_group$Validate.team.edits~ factor(survey_group$Group), data = survey_group) <br>
summary(validate_team_aov)

fix_attribute_aov <-aov(survey_group$Correct.Attributes~ factor(survey_group$Group), data = survey_group) <br>
summary(fix_attribute_aov)

activities_score_aov <-aov(survey_group$Activities.Score~ factor(survey_group$Group), data = survey_group) <br>
summary(activities_score_aov)

instruction_aov <-aov(survey_group$Given.instructions~ factor(survey_group$Group), data = survey_group) <br>
summary(instruction_aov)

new_task_aov <-aov(survey_group$Task.assignment~ factor(survey_group$Group), data = survey_group) <br>
summary(new_task_aov) 

edit_amen_h_aov <-aov(survey_group$Edit.Amenities.H~ factor(survey_group$Group), data = survey_group) <br>
summary(edit_amen_h_aov)  <br>
TukeyHSD(edit_amen_h_aov, conf.level = .95) 


edit_build_h_aov <-aov(survey_group$Edit.Building.H~ factor(survey_group$Group), data = survey_group) <br>
summary(edit_build_h_aov)  <br>
TukeyHSD(edit_build_h_aov, conf.level = .95) 

edit_road_h_aov <-aov(survey_group$Edit.Road.H~ factor(survey_group$Group), data = survey_group) <br>
summary(edit_road_h_aov)  <br>
TukeyHSD(edit_road_h_aov, conf.level = .95) 

edit_nature_h_aov <-aov(survey_group$Edit.Natural.H~ factor(survey_group$Group), data = survey_group) <br>
summary(edit_nature_h_aov)  <br>
TukeyHSD(edit_nature_h_aov, conf.level = .95) 

edit_score_h_aov <-aov(survey_group$Edit.Score.H~ factor(survey_group$Group), data = survey_group) <br>
summary(edit_score_h_aov)  <br>
TukeyHSD(edit_score_h_aov, conf.level = .95) 

create_amen_h_aov <-aov(survey_group$Create.Amenities.H~ factor(survey_group$Group), data = survey_group) <br>
summary(create_amen_h_aov)  <br>
TukeyHSD(create_amen_h_aov, conf.level = .95)

create_build_h_aov <-aov(survey_group$Create.Building.H~ factor(survey_group$Group), data = survey_group) <br>
summary(create_build_h_aov)  <br>
TukeyHSD(create_build_h_aov, conf.level = .95) 

create_road_h_aov <-aov(survey_group$Create.Road.H~ factor(survey_group$Group), data = survey_group) <br>
summary(create_road_h_aov)  <br>
TukeyHSD(create_road_h_aov, conf.level = .95) 

create_nature_h_aov <-aov(survey_group$Create.Natural.H~ factor(survey_group$Group), data = survey_group) <br>
summary(create_nature_h_aov)  <br>
TukeyHSD(create_nature_h_aov, conf.level = .95) 

create_score_h_aov <-aov(survey_group$Create.Score.H~ factor(survey_group$Group), data = survey_group) <br>
summary(create_score_h_aov)  <br>
TukeyHSD(create_score_h_aov, conf.level = .95) 

build_cv_aov <-aov(survey_group$Builds.CV~ factor(survey_group$Group), data = survey_group) <br>
summary(build_cv_aov)

global_data_aov <-aov(survey_group$Improves.global.data~ factor(survey_group$Group), data = survey_group) <br>
summary(global_data_aov)

motivation_score_aov <-aov(survey_group$Motivation.Score~ factor(survey_group$Group), data = survey_group) <br>
summary(motivation_score_aov)

mapathon_p_aov <-aov(survey_group$Participate.in.Mapathon~ factor(survey_group$Group), data = survey_group) <br>
summary(mapathon_p_aov)

mapathon_o_aov <-aov(survey_group$Organize.Mapathon~ factor(survey_group$Group), data = survey_group) <br>
summary(mapathon_o_aov)

continue_osm_aov <-aov(survey_group$Keep.working.in.OSM~ factor(survey_group$Group), data = survey_group) <br>
summary(continue_osm_aov)

continue_map_aov <-aov(survey_group$Continue.Mapping~ factor(survey_group$Group), data = survey_group) <br>
summary(continue_map_aov)

learn_skills_aov <-aov(survey_group$I.am.learning.skills~ factor(survey_group$Group), data = survey_group) <br>
summary(learn_skills_aov)

career_osm_aov <-aov(survey_group$OSM.is.a.career~ factor(survey_group$Group), data = survey_group) <br>
summary(career_osm_aov)

active_community_aov <-aov(survey_group$Active.community.member~ factor(survey_group$Group), data = survey_group) <br>
summary(active_community_aov)

satisfaction_score_aov <-aov(survey_group$Satisfaction.Score~ factor(survey_group$Group), data = survey_group) <br>
summary(satisfaction_score_aov)

kruskal.test(survey_group$Edit.Admin.W ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Edit.Natural.W ~ factor(survey_group$Group), data = survey_group)  <br>
dunnTest(survey_group$Edit.Natural.W ~ factor(survey_group$Group), data = survey_group) 

kruskal.test(survey_group$Create.Admin.W ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Create.Amenity.W ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Create.Natural.W ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Photomapping ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Proprietary.GPS.traces ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Adding.Proprietary.Imagery ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Validate.existing.features ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Correct.shape ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Project.meetings ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Workplace.Score ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Days.using.OSM..not.for.work. ~ factor(survey_group$Group), data = survey_group)  <br>
dunnTest(survey_group$Days.using.OSM..not.for.work. ~ factor(survey_group$Group), data = survey_group) 

kruskal.test(survey_group$Edit.Admin.H ~ factor(survey_group$Group), data = survey_group)  <br>
dunnTest(survey_group$Edit.Admin.H ~ factor(survey_group$Group), data = survey_group) 

kruskal.test(survey_group$Edit.Routes.H ~ factor(survey_group$Group), data = survey_group)  <br>
dunnTest(survey_group$Edit.Routes.H ~ factor(survey_group$Group), data = survey_group) 

kruskal.test(survey_group$Create.Admin.H ~ factor(survey_group$Group), data = survey_group)  <br>
dunnTest(survey_group$Create.Admin.H ~ factor(survey_group$Group), data = survey_group) 

kruskal.test(survey_group$Create.Route.H ~ factor(survey_group$Group), data = survey_group)  <br>
dunnTest(survey_group$Create.Route.H ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$OSM.is.my.job ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Contribute.to.Open.Source ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Improves.local.data ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Learn.more.about.Geospatial ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Builds.technical.skills ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Regional.SotM ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Global.SotM ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$OSM.Email ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$OSM.forum ~ factor(survey_group$Group), data = survey_group)  <br>
dunnTest(survey_group$OSM.forum ~ factor(survey_group$Group), data = survey_group) 

kruskal.test(survey_group$OSM.Mailing.list ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$OSM.chat ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$OSM.communicate ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Community.Score ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$I.enjoy.coworkers ~ factor(survey_group$Group), data = survey_group)

