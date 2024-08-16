
## Set Up

source('descriptiveStats.R')
survey<-read.csv()


## Variables

emp_month<- survey$Employment.monthsemp_month<- emp_month[emp_month!=0]

osm_hrs<- survey$OSM.hours
osm_hrs<- osm_hrs[osm_hrs!=0]

total_emp_month<- survey$Total.Employment.months
total_emp_month<- total_emp_month[total_emp_month!=0]

edit_admin_w<- survey$Edit.Admin.W
edit_admin_w<- edit_admin_w[edit_admin_w!=0]
edit_amen_w<- survey$Edit.Amenity.W
edit_amen_w<- edit_amen_w[edit_amen_w!=0]
edit_build_w<- survey$Edit.Building.W
edit_build_w<- edit_build_w[edit_build_w!=0]
edit_road_w<- survey$Edit.Road.W
edit_road_w<- edit_road_w[edit_road_w!=0]
edit_nature_w<- survey$Edit.Natural.W
edit_nature_w<- edit_nature_w[edit_nature_w!=0]
edit_route_w<- survey$Edit.Routes.W
edit_route_w<- edit_route_w[edit_route_w!=0]
edit_score_w<- survey$Edit.W.score
edit_score_w<- edit_score_w[edit_score_w!=0]

create_admin_w<- survey$Create.Admin.W
create_admin_w<- create_admin_w[create_admin_w!=0]
create_amen_w<- survey$Create.Amenity.W
create_amen_w<- create_amen_w[create_amen_w!=0]
create_build_w<- survey$Create.Building.W
create_build_w<- create_build_w[create_build_w!=0]
create_road_w<- survey$Create.Road.W
create_road_w<- create_road_w[create_road_w!=0]
create_nature_w<- survey$Create.Natural.W
create_nature_w<- create_nature_w[create_nature_w!=0]
create_route_w<- survey$Create.Routes.W
create_route_w<- create_route_w[create_route_w!=0]
create_score_w<- survey$Create.W.score
create_score_w<- create_score_w[create_score_w!=0]

sat_img<- survey$Satellite.Imagery
sat_img<- sat_img[sat_img!=0]
ai_map<- survey$AI.mapping
ai_map<- ai_map[ai_map!=0]
photomap<- survey$Photomapping
photomap<- photomap[photomap!=0]
existing_feat<- survey$Adding.to.existing.features
existing_feat<- existing_feat[existing_feat!=0]
maproulette<- survey$MapRoulette
maproulette<- maproulette[maproulette!=0]
gps_trace<- survey$Proprietary.GPS.traces
gps_trace<- gps_trace[gps_trace!=0]
prop_img<- survey$Adding.Proprietary.Imagery
prop_img<- prop_img[prop_img!=0]
technique_score<- survey$Technique.Score 
technique_score<- technique_score[technique_score!=0]

validate_feat<- survey$Validate.existing.features
validate_feat<- validate_feat[validate_feat!=0]
validate_team<- survey$Validate.team.edits
validate_team<- validate_team[validate_team!=0]
fix_shape<- survey$Correct.shape
fix_shape<- fix_shape[fix_shape!=0]
fix_attribute<- survey$Correct.Attributes
fix_attribute<- fix_attribute[fix_attribute!=0]
activities_score<- survey$Activities.Score
activities_score<- activities_score[activities_score!=0]

instruction<-survey$Given.instructions
instruction<- instruction[instruction!=0]
meeting<- survey$Project.meetings
meeting<- meeting[meeting!=0]
new_task<- survey$Task.assignment
new_task<- new_task[new_task!=0]
workplace_score<- survey$Workplace.Score
workplace_score<- workplace_score[workplace_score!=0]

osm_day<-survey$Days.using.OSM..not.for.work.
osm_day<- osm_day[osm_day!=0]

edit_admin_h<- survey$Edit.Admin.H
edit_admin_h<- edit_admin_h[edit_admin_h!=0]
edit_amen_h<- survey$Edit.Amenities.H
edit_amen_h<- edit_amen_h[edit_amen_h!=0]
edit_build_h<- survey$Edit.Building.H
edit_build_h<- edit_build_h[edit_build_h!=0]
edit_road_h<- survey$Edit.Road.H
edit_road_h<- edit_road_h[edit_road_h!=0]
edit_nature_h<- survey$Edit.Natural.H
edit_nature_h<- edit_nature_h[edit_nature_h!=0]
edit_route_h<- survey$Edit.Routes.H
edit_route_h<- edit_route_h[edit_route_h!=0]
edit_score_h<- survey$Edit.Score.H
edit_score_h<- edit_score_h[edit_score_h!=0]

create_admin_h<- survey$Create.Admin.H
create_admin_h<- create_admin_h[create_admin_h!=0]
create_amen_h<- survey$Create.Amenities.H
create_amen_h<- create_amen_h[create_amen_h!=0]
create_build_h<- survey$Create.Building.H
create_build_h<- create_build_h[create_build_h!=0]
create_road_h<- survey$Create.Road.H
create_road_h<- create_road_h[create_road_h!=0]
create_nature_h<- survey$Create.Natural.H
create_nature_h<- create_nature_h[create_nature_h!=0]
create_route_h<- survey$Create.Route.H
create_route_h<- create_route_h[create_route_h!=0]
create_score_h<- survey$Create.Score.H
create_score_h<- create_score_h[create_score_h!=0]

osm_job<- survey$OSM.is.my.job
osm_job<- osm_job[osm_job!=0]
contribute_open<- survey$Contribute.to.Open.Source
contribute_open<- contribute_open[contribute_open!=0]
local_data<- survey$Improves.local.data
local_data<- local_data[local_data!=0]
learn_geo<- survey$Learn.more.about.Geospatial
learn_geo<- learn_geo[learn_geo!=0]
build_skill<- survey$Builds.technical.skills
build_skill<- build_skill[build_skill!=0]
build_cv<- survey$Builds.CV
build_cv<- build_cv[build_cv!=0]
global_data<- survey$Improves.global.data
global_data<- global_data[global_data!=0]
motivation_score<- survey$Motivation.Score
motivation_score<- motivation_score[motivation_score!=0]

mapathon_p<- survey$Participate.in.Mapathon
mapathon_p<- mapathon_p[mapathon_p!=0]
mapathon_o<- survey$Organize.Mapathon
mapathon_o<- mapathon_o[mapathon_o!=0]
sotm_r<- survey$Regional.SotM
sotm_r<- sotm_r[sotm_r!=0]
sotm_g<- survey$Global.SotM
sotm_g<- sotm_g[sotm_g!=0]
osm_email<- survey$OSM.Email
osm_email<- osm_email[osm_email!=0]
osm_forum<- survey$OSM.forum
osm_forum<- osm_forum[osm_forum!=0]
osm_mail<- survey$OSM.Mailing.list
osm_mail<- osm_mail[osm_mail!=0]
osm_chat<- survey$OSM.chat
osm_chat<- osm_chat[osm_chat!=0]
osm_communicate<- survey$OSM.communicate
osm_communicate<- osm_communicate[osm_communicate!=0]
community_score<- survey$Community.Score
community_score<- community_score[community_score!=0]

continue_osm<- survey$Keep.working.in.OSM
continue_osm<- continue_osm[continue_osm!=0]
continue_map<- survey$Continue.Mapping
continue_map<- continue_map[continue_map!=0]
learn_skills<- survey$I.am.learning.skills
learn_skills<- learn_skills[learn_skills!=0]
coworkers<- survey$I.enjoy.coworkers
coworkers<- coworkers[coworkers!=0]
career_osm<- survey$OSM.is.a.career
career_osm<- career_osm[career_osm!=0]
active_community<- survey$Active.community.member
active_community<- active_community[active_community!=0]
satisfaction_score<- survey$Satisfaction.Score
satisfaction_score<- satisfaction_score[satisfaction_score!=0]

#hourly variables count: 20
emp_month_1<- c(66,58,41,36,12,12,14,1,18,10,17,60,41,56,12,20,27,48)
osm_hrs_1<- c(3,1,0,4,8,0.5,0.5,8,8,6.5,4,5,4,6,2,8,5,8,6)
total_emp_month_1<- c(78,36,61)

edit_admin_w_1<- c(1,2,1,1,1,1,2,2,1,4,4,1,1,1,2,1,1,1,1,1)
edit_amen_w_1<- c(2,3,2,5,2,3,2,3,2,2,4,2,3,5,3,4,4,4,2,3)
edit_build_w_1<- c(3,5,3,3,3,3,2,5,2,5,5,4,5,5,5,1,4,5,5)
edit_road_w_1<- c(3,4,2,5,3,3,2,5,2,4,5,5,5,5,5,4,2,4,5,5)
edit_nature_w_1<- c(1,3,2,3,2,3,2,4,3,2,5,5,5,2,4,3,2,2,1,2)
edit_route_w_1<- c(2,4,2,4,1,3,2,4,2,2,4,5,3,4,5,4,2,2,2,4)
edit_score_w_1<- c(12,21,12,21,12,16,12,23,10,16,27,23,21,22,24,21,12,17,16,20)

create_admin_w_1<- c(1,1,1,1,1,1,2,2,1,2,2,1,1,1,1,1,1,1,1,1)
create_amen_w_1<- c(4,1,2,2,2,3,2,2,2,2,3,1,2,2,2,1,2,1,2,3,2)
create_build_w_1<- c(4,3,3,2,4,3,2,2,3,2,5,4,3,4,5,5,1,4,5,5)
create_road_w_1<- c(4,3,2,2,3,3,2,3,2,25,5,5,4,5,4,1,2,3,3)
create_nature_w_1<- c(3,3,1,1,2,3,2,3,2,2,4,5,4,2,2,1,3,1,1,1)
create_route_w_1<- c(3,3,2,1,1,3,2,3,2,2,4,5,4,4,4,2,1,1,1,2)
create_score_w_1<- c(19,14,11,9,13,16,12,15,12,12,23,21,19,14,9,10,14,14)

sat_img_1<- c(4,3,3,3,3,3,2,5,3,5,5,5,5,5,5,5,1,4,5,5)
ai_map_1<- c(2,2,3,4,3,3,2,4,2,2,3,1,3,2,3,2,4,4,4,4)
photomap_1<- c(3,1,1,1,1,1,3,2,1,1,2,3,1,5,5,1,1,1,2,1,1)
existing_feat_1<- c(2,2,2,4,3,3,2,2,2,2,4,5,5,2,1,3,5,4,5,3)
maproulette_1<- c(2,2,2,4,4,3,2,4,2,3,4,2,3,2,2,5,5,4,5,5)
gps_trace_1<- c(1,1,1,1,1,1,2,3,1,2,3,2,1,1,1,1,1,1,1,1)
prop_img_1<- c(1,1,1,1,2,1,2,2,1,3,2,1,1,1,1,1,1,1,1,1)
technique_score_1<- c(15,12,13,18,17,17,14,21,12,19,24,17,23,18,14,18,18,20,22,20)

validate_feat_1<- c(1,5,3,5,5,5,2,3,4,3,5,1,3,4,5,4,5,4,3,4)
validate_team_1<- c(1,5,4,5,5,5,2,4,2,3,4,1,2,2,3,4,5,4,5,5)
fix_shape_1<- c(4,5,3,3,5,3,2,3,3,3,5,5,5,4,5,5,5,4,4,5)
fix_attribute_1<- c(3,5,3,3,4,3,2,3,3,3,5,5,4,4,5,4,5,2,4,5)
activities_score_1<- c(9,20,13,16,19,16,8,13,12,12,19,12,14,14,18,17,20,14,16,19)

instruction_1<- c(3,5,4,4,2,4,2,4,4,5,2,3,5,4,3,5,5,4,5,4)
meeting_1<- c(4,4,4,4,5,4,2,4,4,5,4,5,5,4,4,4,4,4,4,4)
new_task_1<- c(3,3,3,4,5,3,2,4,3,5,5,3,4,3,4,4,2,3,4,4)
workplace_score_1<- c(10,12,11,12,12,11,6,12,11,15,11,14,11,11,13,11,11,13,12)

osm_day_1<- c(5,1,1,1,1)

edit_admin_h_1<- c(1,1,1,3,1,1)
edit_amen_h_1<- c(4,2,1,3,1,2)
edit_build_h_1<- c(3,4,3,3,2,2)
edit_road_h_1<- c(3,4,3,3,2,3)
edit_nature_h_1<- c(3,2,1,3,1,2)
edit_route_h_1<- c(3,1,3,3,1,2)
edit_score_h_1<- c(17,14,12,18,8,12)

create_admin_h_1<- c(1,1,2,1,1)
create_amen_h_1<- c(2,1,2,1,1)
create_build_h_1<- c(4,2,2,2,3)
create_road_h_1<- c(4,2,2,2,3)
create_nature_h_1<- c(2,1,2,1,1)
create_route_h_1<- c(1,1,2,1,1)
create_score_h_1<- c(14,8,12,8,10)

osm_job_1<- c(2,4,3,5,5,4,5,5,4,4,4,4,4,4,5,5,4,4,3,4)
contribute_open_1<- c(5,4,4,4,4,4,4,4,4,4,5,3,4,5,4,5,5,4,5,4)
local_data_1<- c(5,4,4,4,4,2,5,4,4,4,5,5,4,4,5,4,4,5,4)
learn_geo_1<- c(5,4,4,5,4,4,4,5,4,4,5,5,5,5,4,5,2,4,5,4)
build_skill_1<- c(2,3,4,5,4,4,3,5,4,4,4,5,5,5,3,5,3,4,5,4)
build_cv_1<- c(1,3,2,4,4,4,3,5,3,4,3,5,4,4,3,2,3,2,4)
global_data_1<- c(4,4,4,5,4,4,4,4,4,4,4,5,5,5,4,4,5,4)
motivation_score_1<- c(24,22,25,32,29,28,25,33,27,28,29,32,32,27,25,24,27,30,28)

mapathon_p_1<- c(3,4,3,5,4,2,4,4,4,3,4,4,4,2,4,1,2,2,2)
mapathon_o_1<- c(4,4,2,5,2,3,1,3,1,3,1,1,1,1,1,1,1,1,1)
sotm_r_1<- c(4,1,1,1,2,1,1,1,1,3,1,1,1,1,3,1,1,1,1)
sotm_g_1<- c(3,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1)
osm_email_1<- c(5,4,1,1,1,2,2,2,2,2,1,2,1,2,2,1,1,2,1)
osm_forum_1<- c(5,2,1,2,1,1,1,2,1,2,1,2,1,1,1,1,1,2,1)
osm_mail_1<- c(2,1,1,1,1,1,1,1,1,2,1,1,1,1,1,1,1,2,1)
osm_chat_1<- c(4,1,1,1,1,1,1,1,1,2,1,1,1,1,1,1,1,1,1)
osm_communicate_1<- c(4,1,2,3,2,1,1,2,2,2,2,2,2,2,2,1,2,3)
community_score_1<- c(34,19,13,20,17,14,13,17,14,20,13,15,13,12,16,10,9,14,12)

continue_osm_1<- c(5,3,2,5,4,3,4,4,4,3,4,4,4,4,3,4,4,5,4)
continue_map_1<- c(5,5,5,4,4,4,4,4,3,5,5,4,4,5,3,4,5,4)
learn_skills_1<- c(4,3,3,5,4,4,4,5,4,3,4,5,5,4,4,3,3,5,4)
coworkers_1<- c(4,4,3,5,4,4,4,5,4,4,4,5,5,4,4,4,3,5,4)
career_osm_1<- c(4,3,2,4,4,3,4,4,4,3,3,3,3,3,3,2,3,4,4)
active_community_1<- c(5,3,2,3,4,4,3,3,3,3,3,3,2,3,3,4,2,4,4)
satisfaction_score_1<- c(27,21,17,22,24,22,23,25,23,19,23,25,23,22,22,20,19,28,24)

#annual variables count:2
emp_month_2<- c(12)
osm_hrs_2<- c(1)
total_emp_month_2<- c() #no entries

edit_admin_w_2<- c(1,1)
edit_amen_w_2<- c(4,2)
edit_build_w_2<- c(5,3)
edit_road_w_2<- c(5,3)
edit_nature_w_2<- c(2,3)
edit_route_w_2<- c(3,1)
edit_score_w_2<- c(20,13)

create_admin_w_2<- c(1,1)
create_amen_w_2<- c(4,2)
create_build_w_2<- c(5,3)
create_road_w_2<- c(5,4)
create_nature_w_2<- c(2,2)
create_route_w_2<- c(3,1)
create_score_w_2<- c(20,13)

sat_img_2<- c(5,4)
ai_map_2<- c(1,2)
photomap_2<- c(2,1)
existing_feat_2<- c(4,2)
maproulette_2<- c(5,3)
gps_trace_2<- c(4,1)
prop_img_2<- c(4,1)
technique_score_22<- c(25,14)

validate_feat_2<- c(5,4)
validate_team_2<- c(4,4)
fix_shape_2<- c(5,4)
fix_attribute_2<- c(4,4)
activities_score_2<- c(18,16)

instruction_2<- c(1,4)
meeting_2<- c(4)
new_task_2<- c(2,4)
workplace_score_2<- c(3,12)

osm_day_2<- c(1)

edit_admin_h_2<- c(1,1)
edit_amen_h_2<- c(4,4)
edit_build_h_2<- c(4,5)
edit_road_h_2<- c(4,4)
edit_nature_h_2<- c(1,3)
edit_route_h_2<- c(2,1)
edit_score_h_2<- c(16,18)

create_admin_h_2<- c(1,1)
create_amen_h_2<- c(3,3)
create_build_h_2<- c(4,5)
create_road_h_2<- c(4,4)
create_nature_h_2<- c(1,3)
create_route_h_2<- c(2,1)
create_score_h_2<- c(15,17)

osm_job_2<- c(5,2)
contribute_open_2<- c(4,3)
local_data_2<- c(5,4)
learn_geo_2<- c(3,1)
build_skill_2<- c(2,1)
build_cv_2<- c(2,1)
global_data_2<- c(5,4)
motivation_score_2<- c(26,16)

mapathon_p_2<- c(3,3)
mapathon_o_2<- c(3,4)
sotm_r_2<- c(3,4)
sotm_g_2<- c(3,3)
osm_email_2<- c(4,2)
osm_forum_2<- c(3,4)
osm_mail_2<- c(1,3)
osm_chat_2<- c(2,4)
osm_communicate_2<- c(2,4)
community_score_2<- c(24,31)

continue_osm_2<- c(4,4)
continue_map_2<- c(5,4)
learn_skills_2<- c(3,3)
coworkers_2<- c(5,3)
career_osm_2<- c(2,2)
active_community_2<- c(4,5)
satisfaction_score_2<- c(23,21)


#Prior OSM count: 16
emp_month_3<- c(12,60,36,12,15,17,42,60,48,24,60,48,12,8,60)
osm_hrs_3<- c(3,8,0.5,1,4,5,1,1,0.1,8,8,0,1,0.5,1)
total_emp_month_3<- c(36,12,24)

edit_admin_w_3<- c(1,1,1,2,1,1,1,12,1,5,1,1,1,2)
edit_amen_w_3<- c(2,2,3,3,4,3,1,2,1,1,3,2,4,2,4)
edit_build_w_3<- c(3,5,3,4,4,4,3,2,2,3,4,2,5,3,4)
edit_road_w_3<- c(3,5,3,4,4,5,5,2,2,5,5,2,5,3,5)
edit_nature_w_3<- c(1,2,3,4,4,5,1,2,2,1,3,1,2,3,2)
edit_route_w_3<- c(2,5,3,2,4,3,4,2,1,5,2,1,3,1,2)
edit_score_w_3<- c(12,20,16,19,21,21,15,11,10,16,22,9,20,13,19)

create_admin_w_3<- c(1,1,1,2,1,1,1,2,1,1,4,1,1,1,2)
create_amen_w_3<- c(4,5,3,3,5,2,1,2,1,1,3,2,4,2,3)
create_build_w_3<- c(4,5,3,4,5,3,2,4,2,1,4,2,5,3,4)
create_road_w_3<- c(4,5,3,4,5,5,5,5,2,2,5,1,5,4,5)
create_nature_w_3<- c(3,3,3,4,5,4,1,2,2,1,3,1,2,2,2)
create_route_w_3<- c(3,4,3,2,5,4,3,1,5,2,1,3,1,2)
create_score_w_3<- c(19,23,16,19,26,19,13,15,9,11,21,8,20,13,18)

sat_img_3<- c(4,5,3,4,3,5,5,5,2,5,5,2,5,4,5)
ai_map_3<- c(2,5,3,4,2,3,3,5,2,5,4,1,1,2,4)
photomap_3<- c(3,1,3,4,3,5,5,1,1,3,1,2,1,5)
existing_feat_3<- c(2,3,3,4,3,5,5,1,2,3,2,4,2,5)
maproulette_3<- c(2,5,3,4,2,3,2,4,2,3,5,1,5,3,1)
gps_trace_3<- c(1,1,1,2,1,1,3,2,2,3,2,4,1,1)
prop_img_3<- c(1,1,1,2,1,1,5,1,1,3,1,4,1,1)
technique_score_3<- c(15,21,17,24,15,23,28,14,11,19,26,10,25,14,22)

validate_feat_3<- c(1,5,5,5,3,4,5,2,5,4,2,5,4,5)
validate_team_3<- c(1,5,5,2,2,5,5,1,5,5,1,4,4,3)
fix_shape_3<- c(4,5,3,5,5,5,5,2,5,4,2,5,4,5)
fix_attribute_3<- c(3,5,3,5,4,5,5,2,5,5,2,4,4,5)
activities_score_3<- c(9,20,16,17,14,19,20,7,20,19,7,18,16,18)

instruction_3<- c(3,3,4,4,5,4,2,5,5,3,1,1,4,1)
meeting_3<- c(4,5,4,4,5,4,4,5,5,5,2,4,4)
new_task_3<- c(3,4,3,54,4,4,2,5,5,3,2,2,4,4)
workplace_score_3<- c(10,12,11,12,14,15,8,15,15,11,5,3,12,9)

osm_day_3<- c(5,2,1,1,3,1,5,1,1,4)

edit_admin_h_3<- c(1,1,1,2,1,4,1,1,1,1)
edit_amen_h_3<- c(4,4,3,2,1,4,2,4,4,4)
edit_build_h_3<- c(3,5,3,2,5,2,2,4,5,3)
edit_road_h_3<- c(3,5,3,2,5,5,2,4,4,4)
edit_nature_h_3<- c(3,2,3,2,1,3,1,1,3,3)
edit_route_h_3<- c(3,2,3,2,5,2,1,2,1,2)
edit_score_h_3<- c(17,19,16,12,18,20,9,16,18,17)

create_admin_h_3<- c(1,1,1,2,1,3,1,1,1,1)
create_amen_h_3<- c(4,3,4,2,1,4,2,3,3,4)
create_build_h_3<- c(5,3,4,2,5,3,2,4,5,3)
create_road_h_3<- c(5,3,4,2,5,5,2,4,4,4)
create_nature_h_3<- c(4,3,4,2,1,3,1,1,3,3)
create_route_h_3<- c(2,3,1,5,5,2,1,2,1,2)
create_score_h_3<- c(21,16,18,12,18,20,9,15,17,17)

osm_job_3<- c(2,4,4,4,4,5,2,5,2,4,5,2,5)
contribute_open_3<- c(5,4,4,4,4,2,4,4,5,4,4,3,4)
local_data_3<- c(5,5,4,4,5,4,4,5,3,4,5,4,4)
learn_geo_3<- c(5,5,4,4,5,4,3,5,5,5,3,1,4)
build_skill_3<- c(2,5,4,4,5,4,4,5,5,4,2,1,3)
build_cv_3<- c(1,4,4,4,4,4,5,4,4,2,1,1)
global_data_3<- c(4,5,4,5,4,4,5,5,3,5,4,4)
motivation_score_3<- c(24,32,28,28,32,27,25,34,29,28,26,16,25)

mapathon_p_3<- c(3,5,3,5,4,3,1,5,3,1,3,3,2)
mapathon_o_3<- c(4,5,3,1,1,3,1,5,2,1,3,4,2)
sotm_r_3<- c(4,5,1,2,1,2,3,2,4,1,3,4,3)
sotm_g_3<- c(3,1,1,2,1,1,3,2,4,1,3,3,2)
osm_email_3<- c(5,5,2,2,1,3,2,5,5,1,4,2,2)
osm_forum_3<- c(5,5,1,2,1,3,2,4,5,1,3,4,3)
osm_mail_3<- c(2,5,1,2,1,2,2,5,1,1,3,1)
osm_chat_3<- c(4,5,1,1,1,4,5,5,5,4,2,4,1)
osm_communicate_3<- c(4,5,1,2,2,2,3,5,5,4,2,4,3)
community_score_3<- c(34,41,14,19,13,23,22,33,38,15,24,31,19)

continue_osm_3<- c(5,5,3,4,4,4,5,5,5,4,4,4,5)
continue_map_3<- c(5,5,4,4,4,4,5,4,5,4,5,4,5)
learn_skills_3<- c(4,5,4,4,5,4,5,5,5,5,3,3,4)
coworkers_3<- c(4,5,4,4,5,4,5,5,5,4,5,3,5)
career_osm_3<- c(4,4,3,4,3,4,5,5,5,1,2,2,3)
active_community_3<- c(5,3,4,4,2,4,5,5,5,3,4,5,4)
satisfaction_score_3<- c(27,27,22,24,23,24,30,29,30,21,23,21,26)


#Live/map count: 10
emp_month_4<- c(60,60,60,48,12,27,12,60,12,24)
osm_hrs_4<- c(1,8,1,0,3,8,8,8,0.5,8)
total_emp_month_4<- c(24)

edit_admin_w_4<- c(2,1,1,1,1,1,1,1,1,1)
edit_amen_w_4<- c(4,4,2,2,2,2,4,2,3,1)
edit_build_w_4<- c(4,3,2,2,3,5,1,5,1,3)
edit_road_w_4<- c(5,5,2,2,3,5,2,5,3,5)
edit_nature_w_4<- c(2,2,2,1,1,1,2,2,1,1)
edit_route_w_4<- c(2,2,1,2,2,2,5,1,5)
edit_score_w_4<- c(19,17,11,9,12,16,12,50,10,16)

create_admin_w_4<- c(2,1,2,1,1,1,1,1,1,1)
create_amen_w_4<- c(3,4,2,2,4,3,2,5,2,1)
create_build_w_4<- c(4,3,4,2,4,5,1,5,1,1)
create_road_w_4<- c(5,5,5,1,4,3,1,5,1,2)
create_nature_w_4<- c(2,2,2,1,3,1,3,3,1,1)
create_route_w_4<- c(2,2,4,3,1,1,4,1,5)
create_score_w_4<- c(18,17,15,8,19,14,9,23,7,11)

sat_img_4<- c(5,5,5,2,4,5,1,5,2,5)
ai_map_4<- c(4,1,5,1,2,4,4,5,1,5)
photomap_4<- c(5,4,1,3,1,1,1,1,1)
existing_feat_4<- c(5,5,2,2,5,55,3,3,2)
maproulette_4<- c(1,1,4,1,2,5,5,5,2,3)
gps_trace_4<- c(1,1,2,1,1,1,1,1,2)
prop_img_4<- c(1,1,1,1,1,1,1,1,1)
technique_score_4<- c(22,18,14,10,15,22,18,21,11,19)

validate_feat_4<- c(5,5,5,2,1,3,5,5,3,5)
validate_team_4<- c(3,1,5,1,1,5,5,5,3,5)
fix_shape_4<- c(5,5,5,2,4,4,5,5,1,5)
fix_attribute_4<- c(5,5,5,2,3,4,5,5,3,5)
activities_score_4<- c(18,16,20,7,9,16,20,20,10,20)

instruction_4<- c(1,1,5,1,3,5,5,3,3,5)
meeting_4<- c(4,4,4,2,4,4,4,5,4,5)
new_task_4<- c(4,4,2,2,3,4,2,4,3,5)
workplace_score_4<- c(9,9,8,5,10,13,11,12,10,15)

osm_day_4<- c(4,2,1,5,1,2,1)

edit_admin_h_4<- c(1,1,1,1,1,1,1)
edit_amen_h_4<- c(4,4,2,4,2,4,1)
edit_build_h_4<- c(3,4,2,3,2,5,5)
edit_road_h_4<- c(4,4,2,3,3,5,5)
edit_nature_h_4<- c(3,1,1,3,2,2,1)
edit_route_h_4<- c(2,1,1,3,2,2,5)
edit_score_h_4<- c(17,15,9,17,12,19,18)

create_admin_h_4<- c(1,1,1,1,1,1,1)
create_amen_h_4<- c(4,2,4,2,1,4,1)
create_build_h_4<- c(3,2,4,2,3,5,5)
create_road_h_4<- c(4,3,4,2,3,5,5)
create_nature_h_4<- c(3,1,4,1,1,4,1)
create_route_h_4<- c(2,1,1,1,1,2,5)
create_score_h_4<- c(17,10,18,9,10,21,18)

osm_job_4<- c(5,5,5,4,2,3,4,4,5)
contribute_open_4<- c(4,4,2,4,5,5,5,4,4)
local_data_4<- c(4,5,4,4,5,5,4,5,5)
learn_geo_4<- c(4,3,4,5,5,5,2,5,5)
build_skill_4<- c(3,4,4,4,2,5,3,5,5)
build_cv_4<- c(1,1,4,4,12,2,4,5)
global_data_4<- c(4,4,4,3,4,5,4,5,5)
motivation_score_4<- c(25,26,27,28,24,30,24,32,34)

mapathon_p_4<- c(2,1,3,1,3,2,1,5,5)
mapathon_o_4<- c(2,1,3,1,4,1,1,5,5)
sotm_r_4<- c(3,1,2,1,4,1,1,5,2)
sotm_g_4<- c(2,2,1,1,3,1,1,1,2)
osm_email_4<- c(2,2,3,1,5,2,1,5,5)
osm_forum_4<- c(3,2,3,1,5,2,1,5,4)
osm_mail_4<- c(1,1,2,1,2,2,1,5)
osm_chat_4<- c(1,1,4,4,4,1,1,5,5)
osm_communicate_4<- c(3,3,2,4,4,2,2,5,5)
community_score_4<- c(19,14,23,15,34,14,10,41,33)

continue_osm_4<- c(5,4,4,4,5,5,4,5,5)
continue_map_4<- c(5,5,4,4,5,5,3,5,4)
learn_skills_4<- c(4,4,4,5,4,5,3,5,5)
coworkers_4<- c(5,2,4,4,4,5,4,5,5)
career_osm_4<- c(3,3,4,1,4,4,2,4,5)
active_community_4<- c(4,4,4,3,5,4,4,3,5)
satisfaction_score_4<- c(26,22,24,21,27,28,20,27,29)





##Descriptive stats 

descriptive.stats(emp_month) #normal
descriptive.stats(osm_hrs) #normal
descriptive.stats(total_emp_month) #normal

#Edit matrix work
descriptive.stats(edit_admin_w)
descriptive.stats(edit_amen_w) #normal
descriptive.stats(edit_build_w) #normal close @ 0.065
descriptive.stats(edit_road_w) #normal
descriptive.stats(edit_nature_w)
descriptive.stats(edit_route_w) #normal close @ 0.062
descriptive.stats(edit_score_w) #normal close @ 0.06

#Create matrix work
descriptive.stats(create_admin_w)
descriptive.stats(create_amen_w) 
descriptive.stats(create_build_w) #normal close @ 0.07
descriptive.stats(create_road_w) #normal
descriptive.stats(create_nature_w) 
descriptive.stats(create_route_w) #normal
descriptive.stats(create_score_w) #normal

#Technique matrix
descriptive.stats(sat_img) #normal, close @0.052
descriptive.stats(ai_map) #normal close @ 0.09
descriptive.stats(photomap)
descriptive.stats(existing_feat) #normal close @ 0.068
descriptive.stats(maproulette) #normal
descriptive.stats(gps_trace)
descriptive.stats(prop_img)
descriptive.stats(technique_score) #normal

#Mapping activities matrix
descriptive.stats(validate_feat)
descriptive.stats(validate_team) #normal
descriptive.stats(fix_shape)
descriptive.stats(fix_attribute) #normal
descriptive.stats(activities_score) #normal close @0.071

#Workplace matrix
descriptive.stats(instruction) #normal
descriptive.stats(meeting)
descriptive.stats(new_task) #normal
descriptive.stats(workplace_score)

descriptive.stats(osm_day)

#Edit not for work matrix
descriptive.stats(edit_admin_h) 
descriptive.stats(edit_amen_h) #normal close @ 0.09
descriptive.stats(edit_build_h) #normal
descriptive.stats(edit_road_h) #normal
descriptive.stats(edit_nature_h) #normal close @ 0.07
descriptive.stats(edit_route_h)
descriptive.stats(edit_score_h) #normal

#Create matrix not for work
descriptive.stats(create_admin_h) 
descriptive.stats(create_amen_h) #normal
descriptive.stats(create_build_h) #normal
descriptive.stats(create_road_h) #normal
descriptive.stats(create_nature_h) #normal
descriptive.stats(create_route_h)
descriptive.stats(create_score_h) #normal

#Motivation matrix
descriptive.stats(osm_job)
descriptive.stats(contribute_open)
descriptive.stats(local_data)
descriptive.stats(learn_geo)
descriptive.stats(build_skill)
descriptive.stats(build_cv) #normal close @ 0.09
descriptive.stats(global_data) #normal
descriptive.stats(motivation_score) #normal close @ 0.06 and 0.07

#Community matrix
descriptive.stats(mapathon_p) #normal
descriptive.stats(mapathon_o) #normal, close at 0.062
descriptive.stats(sotm_r)
descriptive.stats(sotm_g)
descriptive.stats(osm_email)
descriptive.stats(osm_forum)
descriptive.stats(osm_mail)
descriptive.stats(osm_chat)
descriptive.stats(osm_communicate)
descriptive.stats(community_score)

#Satisfaction score
descriptive.stats(continue_osm) #normal
descriptive.stats(continue_map) #normal
descriptive.stats(learn_skills) #normal close @ 0.08
descriptive.stats(coworkers)
descriptive.stats(career_osm) #normal
descriptive.stats(active_community) #normal
descriptive.stats(satisfaction_score) #normal

###Analysis
#two sided means checks for significant diff in both directions. Default for both wilcox and t test

#hourly
wilcox.test(emp_month_1, emp_month) 
wilcox.test(osm_hrs_1, osm_hrs)
t.test(total_emp_month_1,total_emp_month)

wilcox.test(edit_admin_w_1, edit_admin_w)
t.test(edit_amen_w_1, edit_amen_w)
t.test(edit_build_w_1, edit_build_w)
wilcox.test(edit_road_w_1, edit_road_w)
wilcox.test(edit_nature_w_1, edit_nature_w)
t.test(edit_route_w_1, edit_route_w)
t.test(edit_score_w_1, edit_score_w)

wilcox.test(create_admin_w_1, create_admin_w)
wilcox.test(create_amen_w_1, create_amen_w)
t.test(create_build_w_1, create_build_w)
wilcox.test(create_road_w_1, create_road_w)
wilcox.test(create_nature_w_1, create_nature_w)
t.test(create_route_w_1, create_route_w)
t.test(create_score_w_1, create_score_w)

wilcox.test(sat_img_1, sat_img)
t.test(ai_map_1, ai_map)
wilcox.test(photomap_1,photomap)
t.test(existing_feat_1, existing_feat)
wilcox.test(maproulette_1, maproulette)
wilcox.test(gps_trace_1, gps_trace)
wilcox.test(prop_img_1, prop_img)
t.test(technique_score_1,technique_score)

wilcox.test(validate_feat_1, validate_feat)
wilcox.test(validate_team_1, validate_team)
wilcox.test(fix_shape_1, fix_shape)
wilcox.test(fix_attribute_1, fix_attribute)
t.test(activities_score_1, activities_score)

t.test(instruction_1, instruction)
wilcox.test(meeting_1, meeting)
t.test(new_task_1, new_task)
wilcox.test(workplace_score_1, workplace_score)

wilcox.test(osm_day_1,osm_day)

wilcox.test(edit_admin_h_1, edit_admin_h)
t.test(edit_amen_h_1, edit_amen_h)
t.test(edit_build_h_1, edit_build_h)
t.test(edit_road_h_1, edit_road_h)
t.test(edit_nature_h_1,edit_nature_h)
wilcox.test(edit_route_h_1, edit_route_h)
t.test(edit_score_h_1, edit_score_h)

wilcox.test(create_admin_h_1, create_admin_h)
t.test(create_amen_h_1, create_amen_h) #sig @0.014
t.test(create_build_h_1, create_build_h)
t.test(create_road_h_1, create_road_h)
t.test(create_nature_h_1, create_nature_h)
wilcox.test(create_route_h_1, create_route_h)
t.test(create_score_h_1, create_score_h) #sig @0.035

wilcox.test(osm_job_1, osm_job)
wilcox.test(contribute_open_1, contribute_open)
wilcox.test(local_data_1, local_data)
wilcox.test(learn_geo_1, learn_geo)
wilcox.test(build_skill_1, build_skill)
t.test(build_cv_1, build_cv)
t.test(global_data_1, global_data)
t.test(motivation_score_1, motivation_score)

t.test(mapathon_p_1, mapathon_p)
t.test(mapathon_o_1, mapathon_o)
wilcox.test(sotm_r_1, sotm_r)
wilcox.test(sotm_g_1, sotm_g)
wilcox.test(osm_email_1, osm_email)
wilcox.test(osm_forum_1, osm_forum)
wilcox.test(osm_mail_1, osm_mail)
wilcox.test(osm_chat_1, osm_chat) #sig @0.044
wilcox.test(osm_chat_1, osm_chat, alternative = 'less') #sig @0.022
wilcox.test(osm_communicate_1, osm_communicate)
wilcox.test(community_score_1, community_score)

t.test(continue_osm_1, continue_osm)
t.test(continue_map_1, continue_map)
t.test(learn_skills_1, learn_skills)
wilcox.test(coworkers_1, coworkers)
t.test(career_osm_1, career_osm)
t.test(active_community_1, active_community)
t.test(satisfaction_score_1, satisfaction_score)

#annual
wilcox.test(emp_month_2, emp_month) 
wilcox.test(osm_hrs_2, osm_hrs)
t.test(total_emp_month_2,total_emp_month)

wilcox.test(edit_admin_w_2, edit_admin_w)
t.test(edit_amen_w_2, edit_amen_w)
t.test(edit_build_w_2, edit_build_w)
wilcox.test(edit_road_w_2, edit_road_w)
wilcox.test(edit_nature_w_2, edit_nature_w)
t.test(edit_route_w_2, edit_route_w)
t.test(edit_score_w_2, edit_score_w)

wilcox.test(create_admin_w_2, create_admin_w)
wilcox.test(create_amen_w_2, create_amen_w)
t.test(create_build_w_2, create_build_w)
wilcox.test(create_road_w_2, create_road_w)
wilcox.test(create_nature_w_2, create_nature_w)
t.test(create_route_w_2, create_route_w)
t.test(create_score_w_2, create_score_w)

wilcox.test(sat_img_2, sat_img)
t.test(ai_map_2, ai_map)
wilcox.test(photomap_2,photomap)
t.test(existing_feat_2, existing_feat)
wilcox.test(maproulette_2, maproulette)
wilcox.test(gps_trace_2, gps_trace)
wilcox.test(prop_img_2, prop_img)
t.test(technique_score_2,technique_score)

wilcox.test(validate_feat_2, validate_feat)
wilcox.test(validate_team_2, validate_team)
wilcox.test(fix_shape_2, fix_shape)
wilcox.test(fix_attribute_2, fix_attribute)
t.test(activities_score_2, activities_score)

t.test(instruction_2, instruction)
wilcox.test(meeting_2, meeting)
t.test(new_task_2, new_task)
wilcox.test(workplace_score_2, workplace_score)

wilcox.test(osm_day_2,osm_day)

wilcox.test(edit_admin_h_2, edit_admin_h)
t.test(edit_amen_h_2, edit_amen_h) #sig @0.00062
t.test(edit_build_h_2, edit_build_h)
t.test(edit_road_h_2, edit_road_h) #sig @0.045
t.test(edit_nature_h_2,edit_nature_h)
wilcox.test(edit_route_h_2, edit_route_h)
t.test(edit_score_h_2, edit_score_h)

wilcox.test(create_admin_h_2, create_admin_h)
t.test(create_amen_h_2, create_amen_h) #sig @ 0.046
t.test(create_build_h_2, create_build_h)
t.test(create_road_h_2, create_road_h)#sig @ 0.029
t.test(create_nature_h_2, create_nature_h)
wilcox.test(create_route_h_2, create_route_h)
t.test(create_score_h_2, create_score_h) 

wilcox.test(osm_job_2, osm_job)
wilcox.test(contribute_open_2, contribute_open)
wilcox.test(local_data_2, local_data)
wilcox.test(learn_geo_2, learn_geo) #sig @ 0.031
wilcox.test(learn_geo_2, learn_geo, alternative = "less") #sig @ 0.015
wilcox.test(build_skill_2, build_skill) #sig @ 0.025
wilcox.test(build_skill_2, build_skill, alternative = 'less') #sig @ 0.012
t.test(build_cv_2, build_cv)
t.test(global_data_2, global_data)
t.test(motivation_score_2, motivation_score)

t.test(mapathon_p_2, mapathon_p)
t.test(mapathon_o_2, mapathon_o)
wilcox.test(sotm_r_2, sotm_r) 
wilcox.test(sotm_g_2, sotm_g) #sig @ 0.029
wilcox.test(sotm_g_2, sotm_g, alternative = 'greater') #sig @ 0.014
wilcox.test(osm_email_2, osm_email)
wilcox.test(osm_forum_2, osm_forum)
wilcox.test(osm_mail_2, osm_mail)
wilcox.test(osm_chat_2, osm_chat) 
wilcox.test(osm_communicate_2, osm_communicate)
wilcox.test(community_score_2, community_score)

t.test(continue_osm_2, continue_osm)
t.test(continue_map_2, continue_map)
t.test(learn_skills_2, learn_skills) #sig @ 3.9x10-9
wilcox.test(coworkers_2, coworkers)
t.test(career_osm_2, career_osm) #sig @ 4.9x10-9
t.test(active_community_2, active_community)
t.test(satisfaction_score_2, satisfaction_score)

#prior osm
wilcox.test(emp_month_3, emp_month) 
wilcox.test(osm_hrs_3, osm_hrs)
t.test(total_emp_month_3,total_emp_month)

wilcox.test(edit_admin_w_3, edit_admin_w)
t.test(edit_amen_w_3, edit_amen_w)
t.test(edit_build_w_3, edit_build_w)
wilcox.test(edit_road_w_3, edit_road_w)
wilcox.test(edit_nature_w_3, edit_nature_w)
t.test(edit_route_w_3, edit_route_w)
t.test(edit_score_w_3, edit_score_w)

wilcox.test(create_admin_w_3, create_admin_w)
wilcox.test(create_amen_w_3, create_amen_w)
t.test(create_build_w_3, create_build_w)
wilcox.test(create_road_w_3, create_road_w)
wilcox.test(create_nature_w_3, create_nature_w)
t.test(create_route_w_3, create_route_w)
t.test(create_score_w_3, create_score_w)

wilcox.test(sat_img_3, sat_img)
t.test(ai_map_3, ai_map)
wilcox.test(photomap_3,photomap)
t.test(existing_feat_3, existing_feat)
wilcox.test(maproulette_3, maproulette)
wilcox.test(gps_trace_3, gps_trace)
wilcox.test(prop_img_3, prop_img)
t.test(technique_score_3,technique_score)

wilcox.test(validate_feat_3, validate_feat)
wilcox.test(validate_team_3, validate_team)
wilcox.test(fix_shape_3, fix_shape)
wilcox.test(fix_attribute_3, fix_attribute)
t.test(activities_score_3, activities_score)

t.test(instruction_3, instruction)
wilcox.test(meeting_3, meeting)
t.test(new_task_3, new_task)
wilcox.test(workplace_score_3, workplace_score)

wilcox.test(osm_day_3,osm_day)

wilcox.test(edit_admin_h_3, edit_admin_h)
t.test(edit_amen_h_3, edit_amen_h)
t.test(edit_build_h_3, edit_build_h)
t.test(edit_road_h_3, edit_road_h)
t.test(edit_nature_h_3,edit_nature_h)
wilcox.test(edit_route_h_3, edit_route_h)
t.test(edit_score_h_3, edit_score_h)

wilcox.test(create_admin_h_3, create_admin_h)
t.test(create_amen_h_3, create_amen_h) 
t.test(create_build_h_3, create_build_h)
t.test(create_road_h_3, create_road_h)
t.test(create_nature_h_3, create_nature_h)
wilcox.test(create_route_h_3, create_route_h)
t.test(create_score_h_3, create_score_h) 

wilcox.test(osm_job_3, osm_job)
wilcox.test(contribute_open_3, contribute_open)
wilcox.test(local_data_3, local_data)
wilcox.test(learn_geo_3, learn_geo)
wilcox.test(build_skill_3, build_skill)
t.test(build_cv_3, build_cv)
t.test(global_data_3, global_data)
t.test(motivation_score_3, motivation_score)

t.test(mapathon_p_3, mapathon_p)
t.test(mapathon_o_3, mapathon_o)
wilcox.test(sotm_r_3, sotm_r) #sig @ 0.04
wilcox.test(sotm_r_3, sotm_r, alternative = 'greater') #sig @ 0.02
wilcox.test(sotm_g_3, sotm_g)
wilcox.test(osm_email_3, osm_email)
wilcox.test(osm_forum_3, osm_forum)
wilcox.test(osm_mail_3, osm_mail)
wilcox.test(osm_chat_3, osm_chat) #sig @ 0.032
wilcox.test(osm_chat_3, osm_chat, alternative = 'greater') #sig @ 0.016
wilcox.test(osm_communicate_3, osm_communicate)
wilcox.test(community_score_3, community_score) #sig @ 0.034

t.test(continue_osm_3, continue_osm)
t.test(continue_map_3, continue_map)
t.test(learn_skills_3, learn_skills)
wilcox.test(coworkers_3, coworkers)
t.test(career_osm_3, career_osm)
t.test(active_community_3, active_community)
t.test(satisfaction_score_3, satisfaction_score)

#map/live
wilcox.test(emp_month_4, emp_month) 
wilcox.test(osm_hrs_4, osm_hrs)
t.test(total_emp_month_4,total_emp_month) #not enough sample values

wilcox.test(edit_admin_w_4, edit_admin_w)
t.test(edit_amen_w_4, edit_amen_w)
t.test(edit_build_w_4, edit_build_w)
wilcox.test(edit_road_w_4, edit_road_w)
wilcox.test(edit_nature_w_4, edit_nature_w) #sig @ 0.009
wilcox.test(edit_nature_w_4, edit_nature_w, alternative = 'less') #sig @ 0.004
t.test(edit_route_w_4, edit_route_w)
t.test(edit_score_w_4, edit_score_w)

wilcox.test(create_admin_w_4, create_admin_w)
wilcox.test(create_amen_w_4, create_amen_w)
t.test(create_build_w_4, create_build_w)
wilcox.test(create_road_w_4, create_road_w)
wilcox.test(create_nature_w_4, create_nature_w)
t.test(create_route_w_4, create_route_w)
t.test(create_score_w_4, create_score_w)

wilcox.test(sat_img_4, sat_img)
t.test(ai_map_4, ai_map)
wilcox.test(photomap_4,photomap)
t.test(existing_feat_4, existing_feat)
wilcox.test(maproulette_4, maproulette)
wilcox.test(gps_trace_4, gps_trace)
wilcox.test(prop_img_4, prop_img)
t.test(technique_score_4,technique_score)

wilcox.test(validate_feat_4, validate_feat)
wilcox.test(validate_team_4, validate_team)
wilcox.test(fix_shape_4, fix_shape)
wilcox.test(fix_attribute_4, fix_attribute)
t.test(activities_score_4, activities_score)

t.test(instruction_4, instruction)
wilcox.test(meeting_4, meeting)
t.test(new_task_4, new_task)
wilcox.test(workplace_score_4, workplace_score)

wilcox.test(osm_day_4,osm_day)

wilcox.test(edit_admin_h_4, edit_admin_h)
t.test(edit_amen_h_4, edit_amen_h)
t.test(edit_build_h_4, edit_build_h)
t.test(edit_road_h_4, edit_road_h)
t.test(edit_nature_h_4,edit_nature_h)
wilcox.test(edit_route_h_4, edit_route_h)
t.test(edit_score_h_4, edit_score_h)

wilcox.test(create_admin_h_4, create_admin_h)
t.test(create_amen_h_4, create_amen_h) 
t.test(create_build_h_4, create_build_h)
t.test(create_road_h_4, create_road_h)
t.test(create_nature_h_4, create_nature_h)
wilcox.test(create_route_h_4, create_route_h)
t.test(create_score_h_4, create_score_h) 

wilcox.test(osm_job_4, osm_job)
wilcox.test(contribute_open_4, contribute_open)
wilcox.test(local_data_4, local_data)
wilcox.test(learn_geo_4, learn_geo)
wilcox.test(build_skill_4, build_skill)
t.test(build_cv_4, build_cv)
t.test(global_data_4, global_data)
t.test(motivation_score_4, motivation_score)

t.test(mapathon_p_4, mapathon_p)
t.test(mapathon_o_4, mapathon_o)
wilcox.test(sotm_r_4, sotm_r)
wilcox.test(sotm_g_4, sotm_g)
wilcox.test(osm_email_4, osm_email)
wilcox.test(osm_forum_4, osm_forum)
wilcox.test(osm_mail_4, osm_mail)
wilcox.test(osm_chat_4, osm_chat) 
wilcox.test(osm_communicate_4, osm_communicate)
wilcox.test(community_score_4, community_score)

t.test(continue_osm_4, continue_osm) #sig @ 0.037
t.test(continue_map_4, continue_map)
t.test(learn_skills_4, learn_skills)
wilcox.test(coworkers_4, coworkers)
t.test(career_osm_4, career_osm)
t.test(active_community_4, active_community)
t.test(satisfaction_score_4, satisfaction_score)



## TYPOLOGY
#make non-parametric editing and comms stuff normal (p value > 0.05) to use st. dev to find sig differences to create editing groups


#Edit matrix work
descriptive.stats(-1/(edit_admin_w)^2) #still not normal
descriptive.stats((edit_nature_w)^0.5) #normal

#Create matrix work
descriptive.stats(-1/(create_admin_w)^2) #still not normal
descriptive.stats((create_amen_w)^0.5) #normal
descriptive.stats((create_nature_w)^0.5) #normal

#Technique matrix
descriptive.stats((photomap)^0.5) #normal, close at 0.066
descriptive.stats(-1/(gps_trace)) #normal
descriptive.stats(-1/(prop_img)^2) #still not normal

#Mapping activities matrix
descriptive.stats((validate_feat)^2) #normal
descriptive.stats((fix_shape)^2) #normal

#Workplace matrix
descriptive.stats((meeting)^2) #normal
descriptive.stats((workplace_score)^2) #normal
descriptive.stats((osm_day)^0.5) #normal, close 0.66

#Edit not for work matrix
descriptive.stats(-1/(edit_admin_h)^2) #still not normal
descriptive.stats((edit_route_h)^0.5) #normal

#Create matrix not for work
descriptive.stats(-1/(create_admin_h)^2) #still not normal
descriptive.stats(log(create_route_h)) #normal

#Motivation matrix
descriptive.stats((osm_job)^2) #normal
descriptive.stats((contribute_open)^2) #normal
descriptive.stats((local_data)^2) #normal
descriptive.stats((learn_geo)^3) #normal
descriptive.stats((build_skill)^2) #normal

#Community matrix
descriptive.stats(log(sotm_r)) #normal, close @ 0.082
descriptive.stats(-1/(sotm_g)^2) #still not normal
descriptive.stats(log(osm_email)) #normal
descriptive.stats((osm_forum)^0.5) #normal, close @ 0.054
descriptive.stats(-1/(osm_mail)^2) #normal, close @0.057
descriptive.stats(-1/(osm_chat)) #normal, close @ 0.062
descriptive.stats((osm_communicate)^0.5) #normal
descriptive.stats(log(community_score)) #normal

#Satisfaction score
descriptive.stats((coworkers)^2) #normal



## ANOVA ##
#p value < 0.05 means that there is sig difference b/w one group

library(multcompView)
#open group csv
survey_group<-read.csv('../data/Jan8_1_group.csv')
View(survey_group)


emp_month_aov <- aov(survey_group$Employment.months ~ factor(survey_group$Group), data = survey_group)
summary(emp_month_aov)

osm_hrs_aov <-aov(survey_group$OSM.hours~ factor(survey_group$Group), data = survey_group)
summary(osm_hrs_aov)

total_emp_month_aov <-aov(survey_group$Total.Employment.months~ factor(survey_group$Group), data = survey_group)
summary(total_emp_month_aov)

#Edit matrix work
edit_amen_w_aov <-aov(survey_group$Edit.Amenity.W~ factor(survey_group$Group), data = survey_group)
summary(edit_amen_w_aov)

edit_build_w_aov <-aov(survey_group$Edit.Building.W~ factor(survey_group$Group), data = survey_group)
summary(edit_build_w_aov)

edit_road_w_aov <-aov(survey_group$Edit.Road.W~ factor(survey_group$Group), data = survey_group)
summary(edit_road_w_aov)

edit_route_w_aov <-aov(survey_group$Edit.Routes.W~ factor(survey_group$Group), data = survey_group)
summary(edit_route_w_aov)

edit_score_w_aov <-aov(survey_group$Edit.W.score~ factor(survey_group$Group), data = survey_group)
summary(edit_score_w_aov)

#Create matrix work
create_build_w_aov <-aov(survey_group$Create.Building.W~ factor(survey_group$Group), data = survey_group)
summary(create_build_w_aov)

create_road_w_aov <-aov(survey_group$Create.Road.W~ factor(survey_group$Group), data = survey_group)
summary(create_road_w_aov)

create_route_w_aov <-aov(survey_group$Create.Routes.W~ factor(survey_group$Group), data = survey_group)
summary(create_route_w_aov)

create_score_w_aov <-aov(survey_group$Create.W.score~ factor(survey_group$Group), data = survey_group)
summary(create_score_w_aov)

#Technique matrix
sat_img_aov <-aov(survey_group$Satellite.Imagery~ factor(survey_group$Group), data = survey_group)
summary(sat_img_aov)

ai_map_aov <-aov(survey_group$AI.mapping~ factor(survey_group$Group), data = survey_group)
summary(ai_map_aov)

existing_feat_aov <-aov(survey_group$Adding.to.existing.features~ factor(survey_group$Group), data = survey_group)
summary(existing_feat_aov)

maproulette_aov <-aov(survey_group$MapRoulette~ factor(survey_group$Group), data = survey_group)
summary(maproulette_aov)

technique_score_aov <-aov(survey_group$Technique.Score~ factor(survey_group$Group), data = survey_group)
summary(technique_score_aov)

#Mapping activities matrix
validate_team_aov <-aov(survey_group$Validate.team.edits~ factor(survey_group$Group), data = survey_group)
summary(validate_team_aov)

fix_attribute_aov <-aov(survey_group$Correct.Attributes~ factor(survey_group$Group), data = survey_group)
summary(fix_attribute_aov)

activities_score_aov <-aov(survey_group$Activities.Score~ factor(survey_group$Group), data = survey_group)
summary(activities_score_aov)

#Workplace matrix
instruction_aov <-aov(survey_group$Given.instructions~ factor(survey_group$Group), data = survey_group)
summary(instruction_aov)

new_task_aov <-aov(survey_group$Task.assignment~ factor(survey_group$Group), data = survey_group)
summary(new_task_aov) 

#Edit not for work matrix
edit_amen_h_aov <-aov(survey_group$Edit.Amenities.H~ factor(survey_group$Group), data = survey_group)
summary(edit_amen_h_aov) #sig

TukeyHSD(edit_amen_h_aov, conf.level = .95) #group 1 is different from others


edit_build_h_aov <-aov(survey_group$Edit.Building.H~ factor(survey_group$Group), data = survey_group)
summary(edit_build_h_aov) #sig

TukeyHSD(edit_build_h_aov, conf.level = .95) #group 1 is different from others

edit_road_h_aov <-aov(survey_group$Edit.Road.H~ factor(survey_group$Group), data = survey_group)
summary(edit_road_h_aov) #sig

TukeyHSD(edit_road_h_aov, conf.level = .95) #group 1 is different from others

edit_nature_h_aov <-aov(survey_group$Edit.Natural.H~ factor(survey_group$Group), data = survey_group)
summary(edit_nature_h_aov) #sig

TukeyHSD(edit_nature_h_aov, conf.level = .95) #sig difference b/w 1 and 3 but not others

edit_score_h_aov <-aov(survey_group$Edit.Score.H~ factor(survey_group$Group), data = survey_group)
summary(edit_score_h_aov) #sig

TukeyHSD(edit_score_h_aov, conf.level = .95) #group 1 is different from others

#Create matrix not for work
create_amen_h_aov <-aov(survey_group$Create.Amenities.H~ factor(survey_group$Group), data = survey_group)
summary(create_amen_h_aov) #sig

TukeyHSD(create_amen_h_aov, conf.level = .95) #group 1 is different

create_build_h_aov <-aov(survey_group$Create.Building.H~ factor(survey_group$Group), data = survey_group)
summary(create_build_h_aov) #sig

TukeyHSD(create_build_h_aov, conf.level = .95) #group 1 is different

create_road_h_aov <-aov(survey_group$Create.Road.H~ factor(survey_group$Group), data = survey_group)
summary(create_road_h_aov) #sig

TukeyHSD(create_road_h_aov, conf.level = .95) #group 1 is different

create_nature_h_aov <-aov(survey_group$Create.Natural.H~ factor(survey_group$Group), data = survey_group)
summary(create_nature_h_aov) #sig

TukeyHSD(create_nature_h_aov, conf.level = .95) #sig difference b/w group 1 and 3, near sig on 1 and 4

create_score_h_aov <-aov(survey_group$Create.Score.H~ factor(survey_group$Group), data = survey_group)
summary(create_score_h_aov) #sig

TukeyHSD(create_score_h_aov, conf.level = .95) #group 1 is different

#Motivation matrix
build_cv_aov <-aov(survey_group$Builds.CV~ factor(survey_group$Group), data = survey_group)
summary(build_cv_aov)

global_data_aov <-aov(survey_group$Improves.global.data~ factor(survey_group$Group), data = survey_group)
summary(global_data_aov)

motivation_score_aov <-aov(survey_group$Motivation.Score~ factor(survey_group$Group), data = survey_group)
summary(motivation_score_aov)

#Community matrix
mapathon_p_aov <-aov(survey_group$Participate.in.Mapathon~ factor(survey_group$Group), data = survey_group)
summary(mapathon_p_aov)

mapathon_o_aov <-aov(survey_group$Organize.Mapathon~ factor(survey_group$Group), data = survey_group)
summary(mapathon_o_aov)


#Satisfaction score
continue_osm_aov <-aov(survey_group$Keep.working.in.OSM~ factor(survey_group$Group), data = survey_group)
summary(continue_osm_aov)

continue_map_aov <-aov(survey_group$Continue.Mapping~ factor(survey_group$Group), data = survey_group)
summary(continue_map_aov)

learn_skills_aov <-aov(survey_group$I.am.learning.skills~ factor(survey_group$Group), data = survey_group)
summary(learn_skills_aov)

career_osm_aov <-aov(survey_group$OSM.is.a.career~ factor(survey_group$Group), data = survey_group)
summary(career_osm_aov)

active_community_aov <-aov(survey_group$Active.community.member~ factor(survey_group$Group), data = survey_group)
summary(active_community_aov)

satisfaction_score_aov <-aov(survey_group$Satisfaction.Score~ factor(survey_group$Group), data = survey_group)
summary(satisfaction_score_aov)


#Kruskal-wallis test for non-para
library(FSA)

kruskal.test(survey_group$Edit.Admin.W ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Edit.Natural.W ~ factor(survey_group$Group), data = survey_group) #sig
dunnTest(survey_group$Edit.Natural.W ~ factor(survey_group$Group), data = survey_group) #sig dif b/w 1 and 4 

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

kruskal.test(survey_group$Days.using.OSM..not.for.work. ~ factor(survey_group$Group), data = survey_group) #sig
dunnTest(survey_group$Days.using.OSM..not.for.work. ~ factor(survey_group$Group), data = survey_group) #sig dif b/w 1-3 and 1-4

kruskal.test(survey_group$Edit.Admin.H ~ factor(survey_group$Group), data = survey_group) #sig
dunnTest(survey_group$Edit.Admin.H ~ factor(survey_group$Group), data = survey_group) #sig dif b/w 1-3

kruskal.test(survey_group$Edit.Routes.H ~ factor(survey_group$Group), data = survey_group) #sig
dunnTest(survey_group$Edit.Routes.H ~ factor(survey_group$Group), data = survey_group) #sig dif b/w 1-3

kruskal.test(survey_group$Create.Admin.H ~ factor(survey_group$Group), data = survey_group) #sig
dunnTest(survey_group$Create.Admin.H ~ factor(survey_group$Group), data = survey_group) #sig dif b/w 1-3

kruskal.test(survey_group$Create.Route.H ~ factor(survey_group$Group), data = survey_group) #sig
dunnTest(survey_group$Create.Route.H ~ factor(survey_group$Group), data = survey_group) #sig dif b/w 1-3

kruskal.test(survey_group$OSM.is.my.job ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Contribute.to.Open.Source ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Improves.local.data ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Learn.more.about.Geospatial ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Builds.technical.skills ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Regional.SotM ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Global.SotM ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$OSM.Email ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$OSM.forum ~ factor(survey_group$Group), data = survey_group) #sig
dunnTest(survey_group$OSM.forum ~ factor(survey_group$Group), data = survey_group) #no significant differences

kruskal.test(survey_group$OSM.Mailing.list ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$OSM.chat ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$OSM.communicate ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$Community.Score ~ factor(survey_group$Group), data = survey_group)

kruskal.test(survey_group$I.enjoy.coworkers ~ factor(survey_group$Group), data = survey_group)

