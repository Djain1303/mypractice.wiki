'use strict';

angular.module('users')
        .service('userService', UserService);

function UserService($q){
    var users = [
        {
            name: 'Divya Jain',
            avatar: 'svg-1',
            content: 'I love cheese, especially mozerella'            
        },
        {
            name: 'Anuj Mathur',
            avatar: 'svg-2',
            content: 'I love abc, especially gdkjsh'            
        },
        {
            name: 'Rajat Jain',
            avatar: 'svg-1',
            content: 'I love vcxe, especially fgvdf'            
        },{
            name: 'Manika Jain',
            avatar: 'svg-1',
            content: 'I love ffd, especially fdgdla'            
        },
        {
            name: 'Harshul Sharma',
            avatar: 'svg-1',
            content: 'I love dfgdfg, especially ghjkl;'            
        },
        {
            name: 'Divya Sharma',
            avatar: 'svg-1',
            content: 'I love chggdsfeese, especially mozbdgghhjerella'            
        }   
    ];
}